VM

- Virtualbox 7.0
- Ubuntu 16 ⇒ Has packages needed to build SpiderMonkey 38 (ES6)
- pyenv ⇒ Enables switching the python version, using python 3.6 to run mercurial (needed for SpiderMonkey repo)

SpiderMonkey

- ES5 ⇒ js24 in ubuntu 16 packages
- ES6 ⇒ js38 built from source
- ES8 ⇒ js52 built from source
- ES9 ⇒ js60 built from source
- ES10 ⇒ js68 in mozilla’s Firefox ftp
- ES11 ⇒ js78 in mozilla’s Firefox ftp
- ES12 ⇒ ??
- ES13 ⇒ js109 in mozilla’s Firefox ftp

V8

- ES5 ⇒ nodejs 0.10.48 installed with n (npm package)
- ES6 ⇒ nodejs 6.17.1 installed with n (npm package)
- ES8 ⇒ nodejs 8.17.0 built v8 ****************closest**************** xxx
- ES9 ⇒ nodejs 10.9.0 built v8 equivelent xxx
- ES10 ⇒ nodejs 12.11.0 build v8 equivelent xxx
- ES11 ⇒ nodejs 14.5.0 built v8 equivelent xxx
- ES12 ⇒ ???
- ES13 ⇒ built v8  11.3.9 (most recent)

link with json of equivelency https://nodejs.org/dist/index.json

## ftp with firefox builds

https://ftp.mozilla.org/pub/firefox/releases/

## building SpiderMonkey

for js38, js52, js60

1) installing pyenv to easily change and install python versions https://github.com/pyenv/pyenv#automatic-installer

- install with the “automatic-installer” (don’t forget to follow the final instructions after installation to add the pyenv environment variables to the `.bashrc`!)
- Install Python build dependencies

2) setting up system for spidermonkey https://firefox-source-docs.mozilla.org/setup/linux_build.html#building-firefox-on-linux

- before starting to follow the steps change python version to 3.6 `pyenv install 3.6` and `pyenv global 3.6`
- follow step 1.1 and 1.2 (in step 1.2 if `hg version` returns `command not found: hg` then you need to add to **$PATH** mercurial default place is `~/.pyenv/versions/3.6.5/bin`)
- follow step 2 (you can decline the mercurial setup stuff since the only purpose is to build SpiderMonkey)

3) setting up mozconfig https://firefox-source-docs.mozilla.org/js/build.html

- use the optimized config and export the `MOZCONFIG` environment variable as described

4) build the various engines (in side the project Firefox repository)

- find the tag correct tag with `hg tags | grep FIREFOX | grep RELEASE | grep END | grep _NN_` where `NN` is the version
- check out the tag with `hg up -C TAG` where `TAG` is the tag from the previous step
- make directory for the build process and `cd` into said directory
- run config `../js/src/config`
- build SpiderMonkey `make -j4 -s`
- the js executable is in `./js/src/shell/js` (assuming starting point in the build process directory)

## building v8

1) install depot_tools https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up

- git clone depot_tools and add them to `$PATH`

2) get v8 (similar to git clone) `fetch v8` 

3) download and add ninja to `$PATH` (ninja is needed in some vesions of v8 and was removed from depot_tools) https://github.com/ninja-build/ninja/releases

4) build v8 (the following commands are ran in the root of the v8 source fetched in step 2) https://v8.dev/docs/build

- just in case there are some unwanted leftovers from previous build `git reset --hard`
- check out the version to build `git checkout vv` where `vv` is the version to build
- `gclient sync -D`
- build dependencies on linux 
`./build/install-build-deps.sh`
- compile v8 `tools/dev/gm.py x64.release.check`

## Sharing a using VM

- to share the vm simply share the vm folder
- to use the VM create a new vm without na ISO and instead of creating a new disk use the vm disk shared