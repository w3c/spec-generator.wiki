As of spec-generator 3.0, the service is now stable enough for us to move it away from labs. spec-generator is available at https://www.w3.org/publications/spec-generator/.

The old URL (https://labs.w3.org/spec-generator/) will remain available until February 2, 2026 to provide time to update scripts. After that date, the service will return a HTTP 410.

Existing scripts that rely upon spec-generator for ReSpec documents can be migrated by changing `labs.w3.org/spec-generator` to `www.w3.org/publications/spec-generator`; all existing parameters still work the same.

For example, if the old command were:
```sh
curl -F "file=@source.html" https://labs.w3.org/spec-generator/ > index.html
```

Then the new command would be:
```sh
curl -F "file=@source.html" https://www.w3.org/publications/spec-generator/ > index.html
```

Or, if the old command were:
```sh
curl https://labs.w3.org/spec-generator/?type=respec"&"url=https://raw.githack.com/ORG/REPO/main/index.html -o _site/index.html -f
```

Then the new command would be:
```sh
curl https://www.w3.org/publications/spec-generator/?type=respec"&"url=https://raw.githack.com/ORG/REPO/main/index.html -o _site/index.html -f
```
