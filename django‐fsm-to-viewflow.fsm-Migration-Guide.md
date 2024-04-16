# django-fsm to viewflow.fsm Migration Guide

django-fsm, first released in 2010, underwent its first major backward-incompatible update with version 2.0 in 2014. A decade later, we've leveraged all that experience to take a significant step forward with the release of version 3.0, now rebranded as the viewflow.fsm package.

This release rolls out a new API that’s not backward compatible but is optimized for modern challenges. This guide aims to smooth out the migration process for you as much as possible.

## Rationale

Initially, django-fsm was designed as an extension of the Django ORM, introducing the custom FSMField. This simple approach was appealing but introduced several limitations for which no satisfactory solutions existed. Persistent issues with methods like .refresh_from_db(), ORM field deferring, and complications with foreign keys were never resolved.

Additionally, combining FSM storage with custom Django fields restricted the use of other Django fields and third-party packages alongside django-fsm.

A frequent debate was whether models should be saved to the database as soon as their state changed. By removing this decision from the library, developers are now free to choose the strategy that best fits their project.

Challenges such as logging state changes were difficult to manage and relied heavily on Django's post-save signals.

FSM inheritance, a highly requested feature, was problematic due to the complexities of Django model inheritance. Also, attaching multiple FSMs to the same model class was not feasible.

viewflow.fsm addresses these issues by decoupling the finite state machine from the Django model, embracing a composition-over-inheritance design principle. This change means no magic is involved in storing states as foreign keys, and integration with APIs like strawberry GraphQL using django-choices fields is now possible.

Furthermore, viewflow.fsm enables calling superclass transition methods without decorators and allows transitions within transitions, facilitating sequential state changes.

By focusing our efforts on the viewflow package, we aim to deliver updates more swiftly and efficiently, ensuring you have access to the latest features and the best support possible.

## License change

To make the open-source version of Viewflow sustainable, it is distributed under a license similar to that of many other FLOSS (Free/Libre and Open Source Software) packages, such as the GCC runtime library.

Viewflow Open Source is licensed under the AGPL (Affero General Public License), with an [additional permission](https://github.com/viewflow/viewflow/blob/main/LICENSE_EXCEPTION) under section 7 of the AGPL. This permission allows users to use the Viewflow library with software under incompatible licenses without breaching the original AGPL v3 requirements, as long as the open-sourced Viewflow source code is not changed or any Viewflow code modifications are shared upon request.

This change in licensing may be a concern for some users who were previously using the BSD-licensed django-fsm. However, the AGPL license with the additional permission aims to strike a balance between maintaining the sustainability of the open-source Viewflow project and allowing compatibility with a wider range of software projects. For users who require more flexibility or commercial support, the Viewflow PRO package is available with a different license.


## Migration Guide

### Installation
Remove the django-fsm package and install django-viewflow instead:

bash
Copy code
pip install django-viewflow
Adding 'viewflow' to your INSTALLED_APPS is not required.

Change State Field
Replace django_fsm.FSMField with a standard Django field, typically CharField or IntegerField, depending on your use case.

```diff
- from django_fsm import FSMField

+ from django.db import models
+ from django.utils.translation import gettext_lazy as _

+ class State(models.TextChoices):
+     NEW = 'NEW', _('New')
+     ...

class SampleModel(models.Model):
-    state = FSMField(default='new')
+    state = models.CharField(
+        max_length=50,
+        default=State.NEW,
+        choices=State.choices
+    )
```

### Flow Class Extraction
Transition methods should be moved into a separate flow class, enhancing modularity and clarity.

```python
from viewflow import fsm

class Flow:
    state = fsm.State(State, default=State.NEW)

    def __init__(self, object):
        self.object = object

    @state.setter
    def _set_object_state(self, value):
        self.object.state = value

    @state.getter
    def _get_object_state(self):
        return self.object.state

    @state.transition(source=State.NEW, target=State.APPROVED)
    def approve(self):
        # Additional logic here
        pass
```

### Using in Views

Instead of directly calling object.approve(), instantiate and use the flow class explicitly.

```python

from django.shortcuts import get_object_or_404, redirect, render
from django.core.exceptions import PermissionDenied
from .forms import ApproveForm
from .models import Sample
from .flows import Flow

def approve(request, object_pk):
    object = get_object_or_404(Sample, pk=object_pk)
    flow = Flow(object)

    if not flow.approve.has_permission(request.user):
        raise PermissionDenied

    form = ApproveForm(request.POST or None, instance=object)
    if form.is_valid():
        form.save(commit=False)
        flow.approve()
        object.save()
        return redirect('../')

    return render(request, 'approve.html', {
        'object': object,
        'flow': flow,
        'form': form
    })
```

### Conclusion

viewflow.fsm significantly expands the capabilities of django-fsm, addressing past design flaws and removing unnecessary complexities in Django integration. For more details, visit the full documentation at [viewflow.fsm documentation](https://docs.viewflow.io/fsm/index.html).