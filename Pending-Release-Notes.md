## New Features
-

## Improvements
- `train-winrm` has options added to allow SSL connection with certificates. In this case, password is not required.

### Test Kitchen Updates 
- `kitchen-vcenter` now supports adding a new network interface to the VM being cloned
- `kitchen-vcenter` now works on Windows host operating system
- `kitchen-azurerm` introduces a new parameter `store_deployment_credentials_in_state` that defaults to `true`

## Bug Fixes
- The parameter `default_chef_server_http_client` is now set when used with CookbookOmnifetch
- `kitchen-azurerm` has temporarily disabled support for specifying a VM availability zone. This allows `kitchen create` to run successfully when availability zone is not configured.

## Backward Incompatibilities
-
