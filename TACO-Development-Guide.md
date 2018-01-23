# Setup development environment
Since TACO is a [Go](https://golang.org/) based project, utilizing [Docker](https://www.docker.com) containers as a cloud deployment architecture, you will need to install a few prerequisites.

## Development prerequisites
1. Install [Go](https://golang.org/)
.. 1. Use the [Go Installer](https://golang.org/doc/install)
.. 1. Or `brew install go`
1. Install [Docker](https://www.docker.com/community-edition#/download)
1. Setup ENV variables
.. 1. Run: `go env`
.. 1. You will see several **GO** prefixed ENV variables
.. 1. Copy the COPATH variable and export it: `export GOPATH="/Users/username/go"`


