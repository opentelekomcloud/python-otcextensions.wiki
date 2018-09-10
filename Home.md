Welcome to the python-otcextensions wiki!

`openstacksdk` is offering an SDK for the OpenStack cloud. `openstackclient` - a command line interface. OpenTelekomCloud is based on the OpenStack and offers some additional services. In order to provide possibility to use those services while using native OpenStack tools this project was born. It injects implementation of the custom services into the `openstacksdk` and provide plugins for `openstackclient`, which will make use of those sdk extensions.

Moreover `Ansible` is also using `openstacksdk` for managing the OpenStack cloud. `otcextensions` project will be used in separate ansible modules to provide support for custom services also there.