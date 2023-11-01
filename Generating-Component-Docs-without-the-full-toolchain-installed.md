If any changes are made to the component docs it is necessary to run:

```sh
make generate-component-docs
```

to generate the associated `cue` files that are use to build the documentation for the `vector.dev` site.

This requires a number of components to be installed. To run this in docker to avoid installing all these components locally run:

```sh
docker run --rm --user "root:root"  -v "$PWD":/usr/src/myapp -w /usr/src/myapp rust:1.73.0 bash -c 'rm -rf /var/lib/dpkg/lock-frontend && apt update && apt install -y protobuf-compiler libsasl2-dev ruby golang && go install cuelang.org/go/cmd/cue@latest && export PATH="$PATH:/root/go/bin" &&  make generate-component-docs'
```

(Thanks to [@RichardoC](https://github.com/RichardoC) for coming up with this)