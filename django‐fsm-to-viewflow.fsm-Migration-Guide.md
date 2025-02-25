# django-fsm to viewflow.fsm Migration Guide

Django-fsm first came out in 2010 and had a big update in 2.0 release at 2014, making it incompatible with earlier versions. Now, ten years later at 2024, it's been updated to version 3.0 and renamed viewflow.fsm.

This new version has a different API that doesn't work with the old one but is better suited for today's needs. This guide will help you switch to the new version as easily as possible.

## Rationale

The initial design of django-fsm had some limitations that might not be fully resolved. It was tightly coupled with the Django ORM, which caused issues with features like refreshing the database and deferring fields. Additionally, combining the FSM storage with custom Django fields restricted the use of other fields and third-party packages.

Logging state changes was also challenging and relied heavily on Django's post-save signals. FSM inheritance and attaching multiple FSMs to the same model class were problematic due to the complexities of Django model inheritance.

These issues were addressed in the new version of the package. viewflow.fsm decouples the finite state machine from the Django model, using a composition-over-inheritance design. This means that storing states as foreign keys is no longer a "magic" operation, and integration with APIs like Strawberry GraphQL using django-choices fields is now possible.

Furthermore, viewflow.fsm enables calling superclass transition methods and allows transitions within transitions, facilitating sequential state changes.


## License change

Transitioning from django-fsm, which is BSD-licensed, to Viewflow might raise concerns due to the different licensing models. To make the open-source version of Viewflow sustainable, it is distributed under a license similar to that of many other FLOSS (Free/Libre and Open Source Software) packages, such as the GCC runtime library.

Viewflow Open Source is licensed under the AGPL (Affero General Public License), with an [additional permission](https://github.com/viewflow/viewflow/blob/main/LICENSE_EXCEPTION) under section 7 of the AGPL. This permission allows users to use the Viewflow library with software under incompatible licenses without breaching the original AGPL v3 requirements, as long as the open-sourced Viewflow source code is not changed or any Viewflow code modifications are shared upon request.

This change in licensing may be a concern for some users who were previously using the BSD-licensed django-fsm. However, the AGPL license with the additional permission aims to strike a balance between maintaining the sustainability of the open-source Viewflow project and allowing compatibility with a wider range of software projects. For users who require more flexibility or commercial support, the Viewflow PRO package is available with a different license.


## Migration Guide

### Installation
Remove the django-fsm package and install django-viewflow instead:

```bash
pip install django-viewflow
```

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

    @state.setter()
    def _set_object_state(self, value):
        self.object.state = value

    @state.getter()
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
Migrations
If you need to drop django_fsm from your project requirements you alos need toupdate your migrations by replacing the specialized FSMField with a regular CharField (max_length=50). 

```diff
@@ class Migration(models.Migration):
    operations = [
        migrations.CreateModel(
            fields=[
-                ("state", django_fsm.FSMField(
+                ("state", models.CharField(
+                   max_length=50,
                    default='NEW',
                    choices=[('NEW', 'New'), ('APPROVED', 'Approved')]
                ))
           ]
         )
    ]
```

### Conclusion

viewflow.fsm significantly expands the capabilities of django-fsm, addressing past design flaws and removing unnecessary complexities in Django integration. For more details, visit the full documentation at [viewflow.fsm documentation](https://docs.viewflow.io/fsm/index.html).