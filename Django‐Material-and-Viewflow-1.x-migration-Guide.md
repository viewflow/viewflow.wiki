# Into

The Viewflow project moved from using MaterialCSS, which is no longer supported, to Google Material Web Components. This is a big change and will cause some compatibility issues. Also, there are more changes to the API. Viewflow 2.0 is a significant update, not just a quick version change like we often see. Writing a guide that covers every possible situation is difficult because Viewflow is used in many ways. So, this guide will focus on the most important parts of the migration. If you have questions, please ask them on GitHub discussions. If you are a pro customer, you can also get private support.

# Conceptual changes

1. Django-fsm and django-material have been merged into django-viewflow. Now, you only need to install django-viewflow (or django-viewflow-pro).

2. The separate material.frontend and viewflow.frontend have been removed. You can now use viewflow's pre-built UI by simply including the desired parts in the common Django urlpatterns configuration.

3. The workflow module now requires the inclusion of the viewflow.workflow app in your INSTALLED_APPS.

4. To enhance customization capabilities, Viewflow 2.0 introduces a new concept: Class-Based URL Configuration, known as Viewsets. This approach consolidates various views and URL configurations for CRUD operations, workflows, and site structure. For more information, please refer to the Viewsets documentation at https://docs.viewflow.io/crud/viewset.html.

# Database changes

## Workflow Module

The migration to Viewflow 2.0 utilizes the same tables as Viewflow 1.0. Simply running the command:

`$ ./manage.py migrate`

should be sufficient to perform the database migration.

## Material Modules

The previously undocumented Material Frontend Module model has been removed.

# Code changes
## settings.py

django-material had been merged into viewflow package. Workflow related things has been moved into `viewflow.workflow` app

```diff
     "viewflow",
-    "viewflow.frontend",
-    "material",
-    "material.frontend",
+    "viewflow.workflow",
```

## urls.py

Following the *explicit better than implicit* comandment, frontend magic related to the autodiscover urls
and applications structure was removed. Instead we introduce Class-based URL configurations. to allow to quicly
enable pre-buit functionallity and customize any part.

```diff
 from django.urls import ipath
-from material.frontend import urls as frontend_urls
+
+from viewflow.contrib.auth import AuthViewset
+from viewflow.urls import Application, Site
+from viewflow.workflow.flow import FlowAppViewset
+
+from helloworld.flows import HelloWorldFlow
+
+site = Site(
+    title="Workflow 101 Demo",
+    viewsets=[
+        FlowAppViewset(HelloWorldFlow, icon="assignment"),
+    ]
+)
  
 urlpatterns = [
-    path(r'', generic.RedirectView.as_view(url='/workflow/', permanent=False)),
-    path(r'', include(frontend_urls)),
+    path("accounts/", AuthViewset().urls),
+    path("", site.urls),
 ]

```

## flows.py
Imports location was changed

```diff
-from viewflow import flow, frontend
-from viewflow.base import this, Flow
-from viewflow.flow.views import CreateProcessView, UpdateProcessView
+from viewflow import this
+from viewflow.workflow import flow
+from viewflow.workflow.flow.views import CreateProcessView, UpdateProcessView
```

Flow nodes now accepts functional-based view as input, instaled of classes

```diff
     start = (
         flow.Start(
-            CreateProcessView,
-            fields=["text"]
+            CreateProcessView.as_view(
+                fields=["text"]
+            )
         ).Permission(
             auto_create=True
         ).Next(this.approve)
 
     approve = (
         flow.View(
-            UpdateProcessView,
-            fields=["approved"]
+            UpdateProcessView.as_view(
+                fields=["approved"]
+            )
         ).Permission(
             auto_create=True
         ).Next(this.check_approve)

```

### decorators

Viewflow 2.0 no longer requires to use @flow_view/@flow_func decorators on views and functions, those could be safely removed 


## models.py

Base workflow model classes now in the different package

```diff
-from viewflow.models import Process
+from viewflow.workflow.models import Process
```

## CRUD

Viewset classes are moved into `viewflow.urls` package

```diff
-from material.frontend.views import ModelViewSet
+from viewflow.urls import ModelViewset
```

Materail CRUD views now located at `viewflow.views`

```diff
-from material.frontend import views
+from viewflow import views
```