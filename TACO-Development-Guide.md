# Setup development environment
Since TACO is a [Go](https://golang.org/) based project, utilizing [Docker](https://www.docker.com) containers as a cloud deployment architecture, you will need to install a few prerequisites.

## Development prerequisites
* Install [Go](https://golang.org/)
  * Use the [Go Installer](https://golang.org/doc/install)
  * Or `brew install go`
* Install [Docker](https://www.docker.com/community-edition#/download)
* Setup ENV variables
  * Run: `go env`
  * You will see several **GO** prefixed ENV variables
  * Copy the COPATH variable and export it: `export GOPATH="/Users/username/go"`

## Download the TACO project
```bash
go get github.com/sul-dlss-labs/taco
```
Will download the TACO project source into `$GOPATH/src/github.com/sul-dlss-labs/taco`

 
