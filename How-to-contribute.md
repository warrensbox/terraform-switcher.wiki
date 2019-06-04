Terraform Switcher

The tfswitch command line tool lets you switch between different versions of terraform. If you do not have a particular version of terraform installed, tfswitch will download the version you desire. The installation is minimal and easy. Once installed, simply select the version you require from the dropdown and start using terraform.

See installation guide here: [tfswitch installtion](https://warrensbox.github.io/terraform-switcher/)

# How To Contribute:
1. Open an issue
2. Fork code from master repo
3. Open a merge request to the **develop** branch


# How to build
1. Check out the master branch
2. You need dep installed (https://golang.github.io/dep/docs/installation.html)
3. Get dependencies: `dep ensure`
4. Build binary: `go build -v -o tfswitch`. This should produce a `tfswitch` binary
5. Edit the code. 
6. Test code: `go test -v ./...`
7. Build again: `go build -v -o tfswitch` and test locally again
8. Open a pull request to the **develop** branch
