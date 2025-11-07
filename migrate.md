git remote add upstream git@github.com:RabbyHub/Rabby.git # only first time
git fetch --tags upstream
git checkout v0.93.59
git checkout -b v0.93.59_no_export
git merge v0.92.80_no_export

nvm use 22
yarn
yarn build:pro

# result build will be in "dist"