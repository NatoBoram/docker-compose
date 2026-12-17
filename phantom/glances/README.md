# Glances

Generate a password and hash:

```sh
./rand.sh
docker run --rm -it -e GLANCES_OPT="--set-password" nicolargo/glances:latest-full
```

Save them at `phantom/glances/secrets/glances.conf`:

```conf
[outputs]
bind_address=0.0.0.0
jwt_secret_key=bymMGva0Em4rN5+EIAXnx99eWsGm4LBmonTyPXjAA3Nj4eGOQM3CKfMTTLaXlqPV+oDw8ln/8S1Wv2s/A9EyYHFM
password=pbkdf2_sha256$600000$b758a6cc5e8f4456b11c8e718587080e$fa01fffad4b30931d58e0e3a4f38c2d2b84dd80edcb57fcb7fe2718dcf8a20dd
username=authentik
webui_allowed_hosts=glances.example.org,localhost
```

In the Authentik provider, set **HTTP-Basic Username Key** to something like `glances_username` and **HTTP-Basic Password Key** to something like `glances_password`.

Finally, edit your group's _Advanced settings_ to include them as attributes:

```yaml
glances_password: 8OxZ-G(D8/WWFf<h,vlm*?*;t-q^Fe]p`o0iUIDpIPj1;oE?//sJ6ATFPnoWCfm2tyYpD;/>
glances_username: authentik
```

> [!NOTE]
> These passwords are for demonstration only and do not match.
