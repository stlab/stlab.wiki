1. `stlab/libraries`
   1. `master` &rarr; `develop` (to pull in any hot fixes over the previous release.)
   1. Bump `develop`'s `version.hpp`, CMakeLists.txt and conanfile.py version
   1. Update CHANGES.md with all recent changes
   1. `develop` &rarr; `coverity`
       1. Clean up any outstanding issues
   1. `develop` &rarr; `master`
   1. Make a new tag for the release
1. `stlab/stlab.github.io`
   1. `master` &rarr; `develop` (to pull in any hot fixes over the previous release.)
   1. Pull or build the docker image (see ./tools/docker-tools/README.md)
   1. Run the docker image (see ./tools/docker-tools/README.md)
   1. Update documentation as needed.
   1. `./about.sh && git commit && git push`
   1. `develop` &rarr; `master`