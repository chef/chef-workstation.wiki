## Updated Tools

### Chef Infra Client 17.1

The Chef Infra Client

### Chef InSpec 4.37.20

Chef InSpec has been updated from 4.36.4 to 4.37.20

### Chef Habitat

The Chef Habitat CLI has been updated from 1.6.288 to 1.6.319 with performance and stability improvements.

### Chef CLI 5.1

The Chef CLI has been updated to 5.1 

### Knife 17.2

The Knife CLI has been updated from 17.0 to 17.2

### Cookstyle

Cookstyle has been updated from 7.10 to 7.13.

## Security

macOS builds of Chef Workstation now ship with OpenSSL 1.1.1, which enabled TLS 1.3 communication with Chef services such as Supermarket, Chef Infra Server, and Chef Habitat Builder.

## Known Issues

Chef Workstation 21.5.420 introduced a regression causing failures when running some knife commands. We are currently working towards a fix for this issue, which we hope to ship in the next release of Chef Workstation. If you encounter failures running knife commands please install [Chef Workstation 21.4.365](https://downloads.chef.io/tools/workstation/stable?v=21.4.365)