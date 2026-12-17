go patches to allow building a package with unused imports, variables or labels.  
helps with editing without LSP, etc.  
`go vet` and frens will not be affected by this, since they use a different (but  
mostly identical) set of sources for all of the syntax stuff.  
these patches have been tested with go1.27.5.  
examples:  
```
$ cat >main.go <<EOF
> package main
> 
> import "fmt"
> import "io"
> 
> func main() {
>       var a int
> b:
> }
> EOF
$ go build main.go 
# command-line-arguments
./main.go:3:8: "fmt" imported and not used
./main.go:4:8: "io" imported and not used
./main.go:7:6: declared and not used: a
./main.go:8:1: label b defined and not used
$ go build -gcflags='-ignoreunusedimports -ignoreunusedvars' main.go 
# command-line-arguments
./main.go:8:1: label b defined and not used
$ go build -gcflags='-ignoreunusedimports -ignoreunusedvars -ignoreunusedlabels' main.go 
$ echo $?
0
$ file main
main: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, Go BuildID=YKm-CdukFhewXUn1Kq_N/Wcq6pt-UqJ1DUEMRhsbb/zwiJbef_n6-Ast0EhSn4/lzurMasZ97Dkgm5wQEzg, BuildID[sha1]=9879db706d9252ca3973f264a719950464c82305, with debug_info, not stripped
$ go clean; go clean -cache; go clean -modcache
$ go build -gcflags=-ignoreunused main.go 
$ go clean; go clean -cache; go clean -modcache
$ export GOIGNOREUNUSED=1
$ go build
go: go.mod file not found in current directory or any parent directory; see 'go help modules'
$ go build main.go 
$ echo $?
0
$ go tool compile -h 2>&1 | grep unused
  -ignoreunused
    	enable all ignoreunused* flags
  -ignoreunusedimports
    	ignore unused imports
  -ignoreunusedlabels
    	ignore unused labels
  -ignoreunusedvars
    	ignore unused variables
```

ignoreunusedimports doesn't conform to the [spec](https://go.dev/ref/spec#Import_declarations):
> An import declaration declares a dependency relation between the importing and imported package. It is illegal for a package to import itself, directly or indirectly, or to directly import a package without referring to any of its exported identifiers. To import a package solely for its side-effects (initialization), use the blank identifier as explicit package name

ignoreunusedvars conforms to the [spec](https://go.dev/ref/spec#Variable_declarations):
> Implementation restriction: A compiler may make it illegal to declare a variable inside a function body if the variable is never used.

ignoreunusedlabels doesn't conform to the [spec](https://go.dev/ref/spec#Label_scopes):
> It is illegal to define a label that is never used.
