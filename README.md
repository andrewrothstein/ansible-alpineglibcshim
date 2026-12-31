andrewrothstein.alpine-glibc-shim
=========
![Build Status](https://github.com/andrewrothstein/ansible-alpineglibcshim/actions/workflows/build.yml/badge.svg)

Mostly pieced together from [alpine-pkg-glibc](https://github.com/sgerrand/alpine-pkg-glibc) and [docker-alpine-glibc](https://github.com/frol/docker-alpine-glibc). Ideally allows me to use glibc compiled stuffs on Alpine Linux.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.alpineglibcshim
  src: https://github.com/andrewrothstein/ansible-alpineglibcshim.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-alpineglibcshim/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.alpineglibcshim
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

`alpine_glibc_shim_provider` selects how glibc support is provided:

* `gcompat` (default): installs Alpine's own `gcompat` package. Maintained and signed by Alpine, works on all architectures. It is a compatibility layer, not a full glibc, so test your binaries.
* `sgerrand`: installs the unofficial [alpine-pkg-glibc](https://github.com/sgerrand/alpine-pkg-glibc) packages (x86_64 only, last release 2.35-r1). Only this provider supports `alpine_glibc_shim_generate_locale`. Set `alpine_glibc_shim_libgcc_s: true` to also install a glibc linked `libgcc_s.so.1` (taken from Debian's `libgcc-s1` package), which Rust and C++ binaries such as `deno` need.

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.alpine-glibc-shim
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
