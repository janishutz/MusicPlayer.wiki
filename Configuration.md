# Config File
MusicPlayer is configured through a `config.yml` file in the same directory as the `musicplayer` executable.
Download the `config.yml` file from the releases, or from the repo directly, it contains explanations for all the options.

Further, if you use the `yaml` language server, you can get completion that are provided by the schema linked in that file.


# Environment Variables (backend only)
The following Environment Variables are used to configure OpenID Connect login (via `.env` file typically):
```env
OIDC_ISSUER=<url>
OIDC_CLIENT_ID=<id>
OIDC_CLIENT_SECRET=<secret>
```
If you further want to use the store SDK, then also add
```env
STORE_SERVICE_ID=<id>
STORE_SERVICE_SECRET=<secret>
```
to the `.env` file.
