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
