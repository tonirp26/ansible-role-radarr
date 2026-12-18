# Ansible Role: Radarr

This role installs the Radarr application on Debian (tested on Debian 13 "Trixie") and also installs the recommended configuration for Movies or Anime, following the TRaSH guide for Radarr.

The role can also help automate the configuration between different *arr suite apps by using a secret manager. I personally prefer OpenBao, so it is the one tested, but in theory HashiCorp Vault should also work.

> [!WARNING]
> The role keeps only the desired state. Quality sizes that are not defined are reset to Radarr's default values, and any custom format, quality profile or download client that is not defined is deleted, including the ones added manually. Torrents already in the download client are not removed, but Radarr stops tracking them.

After running the role, the `radarr` service will be available on the server. The application's web interface can be accessed at `http://{your-server-ip}:7878`.

## Requirements

- When `radarr_enable_secret_manager` is true, the secret must already exist in the secret manager (OpenBao).
- When `radarr_qbittorrent_enabled` is true, qBittorrent must be installed and reachable from Radarr.
- Every `local_path` in `radarr_remote_path_mappings` must already exist on the Radarr host.

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
radarr_repository_path: "/opt/Radarr"
```

Sets the repository destination path; if modified, make sure that the system user `radarr` still has the rights to make modifications.

```yaml
radarr_version: "6.4.4.10685"
```

Sets the desired version of the app; this will be used to get the desired Radarr prebuilt release.

```yaml
radarr_systemd_template: radarr.service.j2
```

The template to use when generating the systemd service.

```yaml
radarr_enable_secret_manager: false
```

When `radarr_enable_secret_manager` is true, the role reads the Radarr API key from the secret manager.

```yaml
radarr_openbao_addr: "{{ lookup('ansible.builtin.env', 'BAO_ADDR') | default('http://127.0.0.1:8200', true) }}"
radarr_openbao_token: "{{ lookup('ansible.builtin.env', 'BAO_TOKEN') }}"
```

By default, the address and token are taken from the `BAO_ADDR` and `BAO_TOKEN` environment variables of the controller, but they can also be defined as regular variables.

> [!NOTE]
> Remember to set your environment variables before executing this role.

```yaml
radarr_openbao_validate_certs: true
radarr_openbao_kv_mount: "secret"
radarr_openbao_secret_path: "radarr"
radarr_openbao_api_key_field: "api_key"
```

From the Ansible controller, the role reads the Radarr API key from OpenBao (KV v2 secret `<mount>/<path>`, field set by `radarr_openbao_api_key_field`), writes it into `/var/lib/radarr/config.xml` and restarts Radarr only if the key changed.

> [!WARNING]
> The key must be 32 lowercase hexadecimal characters. You can generate one with `openssl rand -hex 16`.

```yaml
radarr_admin_username: "admin"
radarr_admin_password: "password"
```

Sets the username and password of the Radarr admin user. The provided values are only for test or temporary use; a production Radarr instance must have a strong private password, kept in an Ansible Vault-encrypted variable rather than plain text.

Radarr creates the user only if its database does not already contain one, so changing these values later does not update an existing user. The username is lowercased by Radarr.

```yaml
radarr_auth_config:
  authenticationMethod: "forms"
  authenticationRequired: "enabled"
  username: "{{ radarr_admin_username }}"
  password: "{{ radarr_admin_password }}"
  passwordConfirmation: "{{ radarr_admin_password }}"
```

Radarr block that establishes the login form and sets the previously defined user and password. If you redefine this block in your playbook, your variable replaces this one entirely, so any key you do not include will not be used. This block also sets the authentication method. Since Radarr v5, authentication cannot be fully disabled; set `authenticationRequired: "disabledForLocalAddresses"` to skip it only for local network addresses.

```yaml
radarr_anime_profile: false
```

This variable defines the profile to use (common movies or anime movies) in the configuration for quality sizes, naming scheme, custom formats and quality profiles.

```yaml
radarr_quality_sizes_movie:
  ...

radarr_quality_sizes_anime:
  ...
```

The quality sizes used by each profile (`_movie` for common movies and `_anime` for anime movies). In case you prefer custom ones, any quality not defined is reset to Radarr's default.

```yaml
radarr_anime_format: "{Movie CleanTitle} ..."
radarr_movie_format: "{Movie CleanTitle} ..."
```

The naming format for each profile; the one applied depends on the `radarr_anime_profile` variable. In the API, this setting is called `standardMovieFormat`.

```yaml
radarr_naming_scheme:
  renameMovies: true
  standardMovieFormat: "{{ radarr_desired_movie_format }}"
  movieFolderFormat: "{Movie CleanTitle} ({Release Year}) {tmdb-{TmdbId}}"
```

The naming scheme block for movies and their folders.

```yaml
radarr_desired_root_folder:
  path: "/data/media/movies"
```

Sets the desired root folder for Radarr. By default, it is the one recommended by the TRaSH folder structure.

```yaml
radarr_media_management:
  enableMediaInfo: true # True by default
  downloadPropersAndRepacks: "doNotPrefer"
```

The variable block for advanced media management configuration; `enableMediaInfo` corresponds to "Analyze video files" in the UI, so it is important to ensure it is true.

```yaml
radarr_anime_custom_formats:
  ...

radarr_movie_custom_formats:
  ...
```

List of custom formats to install from `files/custom_formats`. Each element of the list is a JSON file with the corresponding definition from the TRaSH guides, which is parsed to adapt it for Radarr.

```yaml
radarr_quality_profiles_common:
  - remux+web-1080p.json

radarr_quality_profiles_anime:
  - "[anime]remux-1080p.json"
```

List of quality profiles to install. Each entry is a JSON file stored in `files/quality_profiles/` that describes the desired profile using the quality or quality groups, custom formats and language names.

The order of the `items` list is the quality preference order: the first entry appears at the top of the Radarr quality list and is the most preferred. Qualities inside the same group are treated as equal. Qualities and quality groups not listed are appended below as disabled.

```yaml
radarr_common_language: "Original"
```

`radarr_common_language` sets the language for every profile in `radarr_quality_profiles_common`. It must match a language name returned by Radarr, for example `"Original"` or `"English"`. Anime profiles keep the `language` value defined in their JSON file.

> [!WARNING]
> The role keeps only the custom formats and quality profiles defined in the previous variables, and resets any quality size not defined to Radarr's default. Any other existing custom format or profile is deleted, including Radarr's default profiles and the ones created manually. Radarr refuses to delete a profile that is in use by a movie, import list or collection, so reassign those items before changing the selected profile set.

```yaml
radarr_qbittorrent_enabled: false
```

This variable enables qBittorrent as a download client.

```yaml
radarr_qbittorrent_name: "qBittorrent"
radarr_qbittorrent_host: "localhost"
radarr_qbittorrent_port: 8090
```

`radarr_qbittorrent_name` sets the client name for qBittorrent in Radarr. `radarr_qbittorrent_host` must be set to the address where Radarr can reach the qBittorrent WebUI. `radarr_qbittorrent_port` is the port used by the qBittorrent WebUI; it only needs to be changed if you changed the default port.

```yaml
radarr_qbittorrent_use_ssl: false
radarr_qbittorrent_username: "admin"
radarr_qbittorrent_password: "password"
```

The username and password of the qBittorrent WebUI user. Keep the password in Ansible Vault; **NEVER** add it as clear text. Setting `radarr_qbittorrent_use_ssl` to true forces the use of SSL.

```yaml
radarr_qbittorrent_category: "movies"
```

With Automatic Torrent Management enabled in qBittorrent, the category is the subfolder of the default save path where downloads are stored, for example `/data/torrents/movies`. Radarr creates the category in qBittorrent if it does not exist.

```yaml
radarr_qbittorrent_force_update: false
```

Radarr does not return the stored password, so a password change alone is not detected. Run the role once with `radarr_qbittorrent_force_update: true` to apply it.

> [!WARNING]
> When Radarr creates or updates the client, it tests the connection to qBittorrent and the task fails if that test fails. qBittorrent must be installed and reachable before this role runs.

```yaml
radarr_remote_path_mappings: []
```

List of remote path mappings. Each item has `host`, `remote_path` and `local_path`. Radarr rejects a mapping whose `local_path` does not exist on its server, and the task fails with Radarr's error. The role does not create that folder. See the example below.

> [!WARNING]
> The role keeps only the mappings defined here. Any other remote path mapping is deleted, including mappings added manually. An empty list deletes every mapping.

## Dependencies

None.

## Example Playbook

```yaml
- hosts: server
  vars_files:
    - vars/main.yml
    - /path/to/your/vault.yml
  roles:
    - radarr
```

*Inside `vars/main.yml`*:

```yaml
radarr_version: "6.4.4.10685"

radarr_admin_username: "user"
radarr_admin_password: "{{ vault_radarr_admin_password }}"

radarr_anime_profile: false

radarr_common_language: "English"

radarr_qbittorrent_enabled: true
radarr_qbittorrent_host: "192.168.1.50"
radarr_qbittorrent_username: "{{ vault_qbittorrent_admin_username }}"
radarr_qbittorrent_password: "{{ vault_qbittorrent_admin_password }}"
radarr_remote_path_mappings:
  - host: "192.168.1.50"
    remote_path: "/data/torrents/movies/"
    local_path: "/mnt/data/torrents/movies/"
```

## License

MIT.

The custom formats and quality profiles in `files/` are based on the [TRaSH Guides](https://github.com/TRaSH-Guides/Guides), Copyright (c) 2021 TRaSH, licensed under the MIT License.

## Author Information

This role was created in 2026 by [tonirp26](https://github.com/tonirp26)
