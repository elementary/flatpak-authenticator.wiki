### Setting up a repo with `flat-manager`
* Build `flat-manager` server:
```
git clone https://github.com/flatpak/flat-manager.git
cd flat-manager
sudo apt install cargo libpq-dev
cargo build
```

* Get deps for `flat-manager-client` (Note: we do this in a venv because the version of `aiohttp` in the repos is not new enough):
```
sudo apt install python3-venv libcairo2-dev libpython3-dev libgirepository1.0-dev libostree-dev
python3 -m venv flat-manager-venv
source flat-manager-venv/bin/activate
pip install aiohttp pygobject tenacity 
```

* Setup database for `flat-manager`:
```
sudo apt install postgresql
sudo -u postgres createuser $(whoami)
sudo -u postgres createdb --owner=$(whoami) repo
```

* Configure `flat-manager`:
```
cp example.env .env
cp example-config.json config.json
```

* Edit `config.json`:
    - There is a base64 encoded key at the bottom of the file. By default, this is just "secret" encoded as base64. This will need to be changed for production, but is fine for testing. This is used as the secret for authenticating `flat-manager-client` against the server and essentially gives write access to the repo and allows pushing builds etc.
    - If we don't define an additional secret by adding a `repo-secret` key to `config.json` then the secret used to generate tokens for downloading purchases is assumed to be the same as `secret` described above. For safety/security, add a `repo-secret` setting and set a different base64 encoded key for downloading purchases. This secret can't be used for pushing builds. For example: `"repo-secret": "U0VDUkVUIFBVUkNIQVNFIFRPS0VO"` ("SECRET PURCHASE TOKEN" as base64).
    - In the `stable` repo config under the `path` setting, add `"require-auth-for-token-types": [1],`. This tells `flat-manager` to only serve downloads for applications pushed with `--token-type=1` if a valid token is provided. The token type values are arbitrary and are passed to the authenticator where it can make a decision on how to handle the different types. We only have two types of app (those that can't accept payment and are always free), which get the default token type of 0 (never requires auth), and those that do accept payment, which will require auth.

* Set up repositories:
```
sudo apt install ostree
ostree --repo=repo init --mode=archive-z2
ostree --repo=beta-repo init --mode=archive-z2
mkdir build-repo
```

* Build an app:
```
sudo apt install flatpak-builder
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
git clone https://github.com/flathub/com.github.cassidyjames.dippi test-build
cd test-build
flatpak-builder --install-deps-from=flathub --repo local-repo builddir com.github.cassidyjames.dippi.json
```

* In a separate terminal, from the `flat-manager` directory, run server:
```
cargo run --bin flat-manager
```

* Push app to repo (assuming default "secret" admin token):
```
export REPO_TOKEN=$(echo -n "secret" | base64 | cargo run --bin gentoken -- --base64 --secret-file - --name test)
python flat-manager-client push --publish --token-type=1 $(python flat-manager-client create http://127.0.0.1:8080 stable) test-build/local-repo
```

* Wait a few seconds for the repo to update, then add repo to flatpak:

```
flatpak remote-add --user --no-gpg-verify --authenticator-name=io.elementary.FlatpakAuthenticator --authenticator-option=url="http://localhost:5000" test-auth http://localhost:8080/repo/stable
```

We add the repo hosted by `flat-manager` as a flatpak remote and pass in two extra arguments that tell it to communicate with an authenticator on the DBus name `io.elementary.FlatpakAuthenticator` if necessary and to pass the specified `url` option to that authenticator.

Note: it seems to be possible for the remote to override this `url` option. For example, if you add the remote `http://flatauth.mooo.com:6042/repo/testauth`, it will override the authenticator url option even if you change it.


### Setting up the authenticator
```
git clone https://github.com/elementary/flatpak-authenticator.git -b prototype
cd flatpak-authenticator
```

Note, the `master` branch is a (poor) re-implementation of https://github.com/flatpak/flatpak-sample-authenticator in Vala, whereas the `prototype` branch is the work towards making an authenticator that fits elementary's pay what you want goals.

```
meson build && cd build
ninja
G_MESSAGES_DEBUG=all ./io.elementary.flatpak-authenticator
```

Trying to install the application build and pushed into the `flat-manager` remote as described above should now result in the authenticator being called upon:

```
flatpak install test-auth com.github.cassidyjames.dippi
```

The authenticator isn't able to do much or work very well without it's backing API however, so see the next section for how to set that up

### Setting up the API server

Install deps and run server:
```
git clone https://github.com/davidmhewitt/flatpak-auth-api.git
cd flatpak-auth-api
python3 -m venv flatpak-auth-venv
source flatpak-auth-venv/bin/activate
pip install flask flask-restful flask-sqlalchemy flask-jwt-extended passlib
FLASK_APP=run.py FLASK_DEBUG=1 flask run
```

Create a user:
```
curl -d '{"username":"test", "password":"test"}' -H "Content-Type: application/json" -X POST http://localhost:5000/registration
```
