Use the checklist below as a guide:

- [ ] Update Stack resolver in `stack.yaml`
- [ ] Modify `tested-with` section in `package.yaml`
- [ ] Build and push the new compiler docker image, see instructions here [docker/README.md](https://github.com/anoma/juvix/blob/main/docker/README.md): `ghcr.io/paulcadman/ghc-alpine:9.2.7 container`.
- [ ] Update Linux Github Action workflow in `.github/workflows/linux-static-binary.yaml` and adjust `docker/Dockerfile-ghc-alpine-9.2.7`
- [ ] Revise GHC/Stack/Cabal versions in `.devcontainer/Dockerfile`
- [ ] Refresh Cabal configuration in `cabal-project`