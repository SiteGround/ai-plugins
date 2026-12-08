# Packing and uploading the project

The archive is a `.zip`, `.tar.gz` or `.tgz` with `package.json` at its top level. Leave out `node_modules`, `.git`, build output and every file that holds a secret: dependencies are installed and the app is built on the server, and secrets are set as environment variables of the live project (`set_nodejs_env_var`). Pack symbolic links as links, never as the files they point to, so nothing from outside the project gets in.

## 1. Find the files that hold secrets

The commands in step 2 leave out every `.env` file, in subfolders too. Other files can hold secrets as well: private keys, registry tokens in `.npmrc` or `.yarnrc.yml`, cloud credentials and key stores. List them from the project directory.

macOS and Linux:

```sh
grep -rlI --exclude-dir=node_modules --exclude-dir=.git --exclude='.env*' -e 'PRIVATE KEY' -e '_authToken' -e 'npmAuthToken' -e '_password' -e 'aws_secret_access_key' -e '"private_key"' .
find . \( -name node_modules -o -name .git \) -prune -o -type f \( -name '*.p12' -o -name '*.pfx' -o -name '*.jks' -o -name '*.keystore' \) -print
```

Windows (PowerShell):

```powershell
Get-ChildItem -Recurse -File -Force -Exclude '.env*' | Where-Object { $_.FullName -notmatch '\\(node_modules|\.git)\\' } | Where-Object { $_.Extension -in '.p12', '.pfx', '.jks', '.keystore' -or (Select-String -LiteralPath $_.FullName -SimpleMatch -Quiet -Pattern 'PRIVATE KEY', '_authToken', 'npmAuthToken', '_password', 'aws_secret_access_key', '"private_key"') } | Resolve-Path -Relative
```

Open each file listed and leave out the ones that do hold a secret: add its path, relative to the project and with forward slashes, to the command in step 2, as another `'<path>'` after `-x` for `zip`, or another `--exclude=<path>` for `tar`, which can also leave out a file of the same name in a subfolder. If the app needs a secret from one of those files, it has to read it from an environment variable instead, set once the project is live: show the user the change.

## 2. Pack, check and upload in one command

Run the block as one command from the project directory, with `<upload_url>` replaced by the address from `create_archive_upload`, kept inside the single quotes. Use it only if it starts with `https://` and has no spaces or quotes. Put nothing else from the server into the command. Don't split it: a shell variable such as `$dir` is gone once a command ends, and many agents start a new shell for every command. The block makes the archive in a new temporary folder outside the project, because `zip` adds to an archive that already exists and would keep files deleted from the project. It prints the archive's size and deletes the folder at the end, since the folder holds a copy of the project's source.

macOS and Linux, with `zip` (`-y` packs symbolic links as links):

```sh
dir=$(mktemp -d) &&
zip -r -q -y "$dir/app.zip" . -x 'node_modules/*' '*/node_modules/*' '.git/*' 'dist/*' 'build/*' '.next/*' 'out/*' '.env*' '*/.env*' &&
size=$(wc -c < "$dir/app.zip" | tr -d ' ') && echo "Archive size: $size bytes" &&
curl -F "file=@$dir/app.zip" '<upload_url>'
rm -rf "$dir"
```

Or without `zip` (`tar` leaves these names out in every folder, and packs symbolic links as links by itself):

```sh
dir=$(mktemp -d) &&
tar -czf "$dir/app.tar.gz" --exclude=node_modules --exclude=.git --exclude=dist --exclude=build --exclude=.next --exclude=out --exclude='.env*' . &&
size=$(wc -c < "$dir/app.tar.gz" | tr -d ' ') && echo "Archive size: $size bytes" &&
curl -F "file=@$dir/app.tar.gz" '<upload_url>'
rm -rf "$dir"
```

Windows (PowerShell): Windows 10 and later ship `tar.exe`, which writes a `.zip` when the name ends in `.zip`, leaves these names out in every folder and packs symbolic links as links. Call `curl.exe`, not `curl`, which is an alias for a different command there.

```powershell
$dir = Join-Path $env:TEMP ([guid]::NewGuid())
New-Item -ItemType Directory -Path $dir | Out-Null
tar.exe -a -c -f "$dir\app.zip" --exclude=node_modules --exclude=.git --exclude=dist --exclude=build --exclude=.next --exclude=out --exclude=.env* .
if ($LASTEXITCODE -eq 0) {
    $size = (Get-Item "$dir\app.zip").Length
    "Archive size: $size bytes"
    curl.exe -F "file=@$dir\app.zip" '<upload_url>'
}
Remove-Item -Recurse -Force $dir
```

`Compress-Archive` can't leave folders out, so avoid it for projects that have `node_modules`.

The upload's response is JSON with the `archive_handle`. If the upload is refused because the archive is too large (`archive_too_large`, over `max_bytes`): find what makes the archive large, such as media or data files the app doesn't need, leave it out and run the block again.
