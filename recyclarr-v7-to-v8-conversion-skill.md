# Skill: Convert Recyclarr v7 Configuration to Recyclarr v8

## Purpose
Convert an existing Recyclarr v7 YAML configuration to a Recyclarr v8 compatible configuration while preserving existing Radarr/Sonarr profile names, avoiding duplicate quality profiles, and keeping manually managed custom formats intact.

Use this skill when the user provides a Recyclarr v7 `recyclarr.yml`, `config.yml`, or similar YAML file and asks to convert, upgrade, migrate, or fix it for Recyclarr v8.

## Required Inputs
- Source YAML file, usually `recyclarr.yml`
- Target Recyclarr version, default: `8.x`
- Whether Radarr/Sonarr profiles already exist in the service
- Whether custom profile names must be preserved

If not stated, assume:
- Existing profiles must be preserved
- Existing names must be preserved for first sync
- Guide backed quality profiles should replace removed official templates where possible
- Manual custom formats should be retained unless clearly replaced by guide backed profiles or custom format groups

## Required External Resources
Use current official Recyclarr documentation before converting.

Primary resources:
- Recyclarr v8 upgrade guide: https://recyclarr.dev/guide/upgrade-guide/v8.0/
- Recyclarr configuration reference: https://recyclarr.dev/reference/configuration/basic/
- Quality profiles reference: https://recyclarr.dev/reference/configuration/quality-profiles/
- Custom formats reference: https://recyclarr.dev/reference/configuration/custom-formats/
- Quality definitions reference: https://recyclarr.dev/reference/configuration/quality-definitions/
- Include reference: https://recyclarr.dev/reference/configuration/include/
- Configuration examples: https://recyclarr.dev/reference/config-examples/

CLI discovery resources:
```bash
recyclarr list quality-profiles radarr
recyclarr list quality-profiles sonarr
recyclarr list custom-formats radarr
recyclarr list custom-formats sonarr
recyclarr list score-sets radarr
recyclarr list score-sets sonarr
```

Docker equivalents:
```bash
docker exec -it recyclarr recyclarr list quality-profiles radarr
docker exec -it recyclarr recyclarr list quality-profiles sonarr
docker exec -it recyclarr recyclarr list custom-formats radarr
docker exec -it recyclarr recyclarr list custom-formats sonarr
docker exec -it recyclarr recyclarr list score-sets radarr
docker exec -it recyclarr recyclarr list score-sets sonarr
```

## Core v8 Changes to Apply

### 1. Remove official include templates
Recyclarr v8 removed official config template includes.

Remove blocks like:
```yaml
include:
  - template: radarr-custom-formats-hd-bluray-web
  - template: radarr-quality-profile-hd-bluray-web
  - template: radarr-quality-definition-movie
```

Replace with guide backed quality profiles plus explicit quality definition when needed:
```yaml
quality_definition:
  type: movie

quality_profiles:
  - trash_id: d1d67249d3890e49bc12e275d989a7e9 # HD Bluray + WEB
    name: HD Bluray + WEB
    reset_unmatched_scores:
      enabled: true
```

Local includes remain valid, but relative local include files should live under `${appdatadir}/includes`, not `${appdatadir}/configs`.

Valid local include example:
```yaml
include:
  - config: local/my-include.yml
```

Invalid removed official template example:
```yaml
include:
  - template: radarr-quality-profile-hd-bluray-web
```

### 2. Convert guide-backed quality profiles
Prefer guide backed profiles where the old v7 profile corresponds to a TRaSH Guide profile.

Pattern:
```yaml
quality_profiles:
  - trash_id: <guide_quality_profile_trash_id>
    name: <existing_service_profile_name>
    reset_unmatched_scores:
      enabled: true
```

Keep `name:` during first sync if the profile already exists in Radarr/Sonarr. The name must match the existing profile exactly. This allows adoption and prevents duplicate profiles.

After successful adoption and sync, `name:` may remain to preserve the custom name. Remove `name:` only if the user wants the official guide name.

### 3. Rename custom_formats quality_profiles to assign_scores_to
In Recyclarr v8, under `custom_formats`, the old nested key `quality_profiles` was renamed to `assign_scores_to`.

Before:
```yaml
custom_formats:
  - trash_ids:
      - ed38b889b31be83fda192888e2286d83 # BR-DISK
    quality_profiles:
      - name: HD Bluray + WEB
```

After:
```yaml
custom_formats:
  - trash_ids:
      - ed38b889b31be83fda192888e2286d83 # BR-DISK
    assign_scores_to:
      - name: HD Bluray + WEB
```

Do not change the top-level `quality_profiles:` key. Only rename the key below each `custom_formats:` item.

### 4. Remove replace_existing_custom_formats
Remove:
```yaml
replace_existing_custom_formats: true
```

Recyclarr v8 tracks custom formats by state and matching. Keep `delete_old_custom_formats` only if intentional.

### 5. Convert repository settings if present
Old v7 style:
```yaml
repositories:
  trash_guides:
    clone_url: https://github.com/TRaSH-Guides/Guides.git
    branch: master
  config_templates:
    clone_url: https://github.com/recyclarr/config-templates.git
    branch: master
```

New v8 style:
```yaml
resource_providers:
  - name: trash-guides
    type: trash-guides
    clone_url: https://github.com/TRaSH-Guides/Guides.git
    reference: master
    replace_default: true

  - name: config-templates
    type: config-templates
    clone_url: https://github.com/recyclarr/config-templates.git
    reference: master
    replace_default: true
```

If no `repositories:` block exists, do not add `resource_providers:`. Official sources are included automatically.

### 6. Replace removed CLI flags
Replace:
```bash
recyclarr sync --debug
```

With:
```bash
recyclarr sync --log debug
```

### 7. Replace removed environment variable
Replace:
```bash
RECYCLARR_APP_DATA=/path/to/appdata
```

With:
```bash
RECYCLARR_CONFIG_DIR=/path/to/appdata
```

Optional:
```bash
RECYCLARR_DATA_DIR=/path/to/ephemeral-data
```

### 8. Replace removed --app-data option
Do not use:
```bash
recyclarr --app-data /path sync
```

Use environment variable instead:
```bash
RECYCLARR_CONFIG_DIR=/path recyclarr sync
```

## Common Guide Profile Mappings
Use the official v8 guide profile reference first. The table below is a practical starting set.

### Radarr
| Old v7 profile or template | v8 guide profile | v8 trash_id |
|---|---|---|
| HD Bluray + WEB | HD Bluray + WEB | d1d67249d3890e49bc12e275d989a7e9 |
| UHD Bluray + WEB | UHD Bluray + WEB | 64fb5f9858489bdac2af690e27c8f42f |
| HD Bluray + WEB (GER) | [German] HD Bluray + WEB | 2b90e905c99490edc7c7a5787443748b |
| HD Remux + WEB (GER) | [German] HD Remux + WEB | c13c33fdd2c306266b34cb9946de5919 |
| UHD Bluray + WEB (GER) | [German] UHD Bluray + WEB | 27cc3d153c0a799fd139ef1ff4c4cc42 |
| UHD Bluray + WEB (GER) (Alt.) | [German] UHD Bluray + WEB (Alternative) | 425da1ba30711b55d2eb371437ec98d7 |
| Remux + WEB 2160p (GER) | [German] Remux + WEB 2160p | 79faa9943cef2f510b997b1f2a9f3ea6 |
| Remux-1080p - Anime | [Anime] Remux-1080p | 722b624f9af1e492284c4bc842153a38 |
| FR-MULTi-VO-HD | [French MULTi.VO] HD Bluray + WEB | 2572ce3ea4eef1c19d59e0e20ed1cea7 |
| FR-REMUX-MULTi-VO-HD | [French MULTi.VO] HD Remux (1080p) | c6460a102b312200c095a2d0982e0461 |
| FR-MULTi-VO-UHD | [French MULTi.VO] UHD Bluray + WEB | 92ead7022d13a7858d54e328e6a2f8f9 |
| FR-REMUX-MULTi-VO-UHD | [French MULTi.VO] UHD Remux (2160p) | 1fef28c8c919f31cd86283b1baf527d4 |

### Sonarr v4
| Old v7 profile or template | v8 guide profile | v8 trash_id |
|---|---|---|
| WEB-1080p | WEB-1080p | 72dae194fc92bf828f32cde7744e51a1 |
| HD Bluray + WEB (GER) | [German] HD Bluray + WEB | dca7e5e9e99c703bcbdaaa471dd40e98 |
| HD Remux + WEB (GER) | [German] HD Remux + WEB | 0dd5f085ed61a1e01f6d347779dfa1bc |
| UHD Bluray + WEB (GER) | [German] UHD Bluray + WEB | 3b0fa37fddaaefc931b75f2889d4b4f5 |
| UHD Bluray + WEB (GER) (Alt.) | [German] UHD Bluray + WEB (Alternative) | 7324309a7d1e10dc0dc2cea6c70ed852 |
| UHD Remux + WEB (GER) | [German] UHD Remux + WEB | 08cececf1840290f6fd490b7d79e8642 |
| Remux-1080p - Anime | [Anime] Remux-1080p | 20e0fc959f1f1704bed501f23bdae76f |
| FR-MULTi-VO-WEB-1080p | [French MULTi.VO] HD Bluray + WEB (1080p) | 4c48f506c1116a3a57ae33f12346bd15 |
| FR-MULTi-VO-WEB-2160p | [French MULTi.VO] UHD Bluray + WEB (2160p) | 6fa7364373e8f06206871d9c20a4fb3e |

## Conversion Procedure

### Step 1: Parse the source YAML
Identify:
- Top-level `radarr:` and `sonarr:` blocks
- Instance names, for example `hd-bluray-web` or `web-1080p-v4`
- `base_url` and `api_key`
- `include:` sections
- `quality_definition:` sections
- Top-level `quality_profiles:` sections
- `custom_formats:` sections
- Existing profile names referenced in `assign_scores_to` or legacy `quality_profiles`
- Deprecated global sections such as `repositories:`

### Step 2: Preserve service connection data
Do not change:
```yaml
base_url:
api_key:
```

Do not invent API keys or URLs.

### Step 3: Remove official template includes
Remove any `include:` item with `template:` if it refers to official Recyclarr config templates.

Keep `include:` items with `config:` because local includes remain valid.

### Step 4: Reconstruct quality definitions
If the old include used quality definitions, replace with explicit v8 quality definition.

Radarr movie:
```yaml
quality_definition:
  type: movie
```

Sonarr series:
```yaml
quality_definition:
  type: series
```

Use only if the old config had the equivalent include or already managed quality sizes.

### Step 5: Reconstruct guide-backed quality profiles
For every old template-backed profile, add a v8 `quality_profiles:` entry with `trash_id`.

If the user already has the profile in Radarr/Sonarr, keep its current name:
```yaml
quality_profiles:
  - trash_id: 2b90e905c99490edc7c7a5787443748b # [German] HD Bluray + WEB
    name: HD Bluray + WEB (OTON)
    reset_unmatched_scores:
      enabled: true
```

Use the current profile name for adoption, even if the guide name differs. Example: `OTON` may be a local name for German HD Bluray + WEB.

### Step 6: Preserve manual profiles only when no guide equivalent exists
If a profile is highly customized and no guide-backed equivalent exists:
- Keep it as manual YAML
- Ensure all profile references match exactly
- Do not add `trash_id`

Manual profile example:
```yaml
quality_profiles:
  - name: Custom HD Profile
    reset_unmatched_scores:
      enabled: true
    upgrade:
      allowed: true
      until_quality: Bluray-1080p
      until_score: 10000
    min_format_score: 0
    quality_sort: top
    qualities:
      - name: Bluray-1080p
      - name: WEB 1080p
        qualities:
          - WEBRip-1080p
          - WEBDL-1080p
```

### Step 7: Convert custom format score assignments
Inside each `custom_formats:` item:
- Rename nested `quality_profiles:` to `assign_scores_to:`
- Keep `trash_ids:`
- Keep score overrides
- Keep comments beside trash IDs
- Make sure each target profile name exists or is defined in top-level `quality_profiles:`

Before:
```yaml
custom_formats:
  - trash_ids:
      - dc98083864ea246d05a42df0d05f81cc # x265 HD
    quality_profiles:
      - name: HD Bluray + WEB
        score: -10000
```

After:
```yaml
custom_formats:
  - trash_ids:
      - dc98083864ea246d05a42df0d05f81cc # x265 HD
    assign_scores_to:
      - name: HD Bluray + WEB
        score: -10000
```

### Step 8: Validate profile references
Every `assign_scores_to` target must resolve to either:
```yaml
- name: <existing profile name>
```

or:
```yaml
- trash_id: <profile trash id>
```

Use `name` when:
- The profile is a local variant
- Multiple profiles share the same `trash_id`
- A custom name must be preserved

Use `trash_id` when:
- Exactly one guide-backed profile with that `trash_id` exists
- Avoiding future guide name changes is preferred

### Step 9: Output a complete v8 YAML
Do not output snippets unless explicitly requested. Provide the full file.

Recommended structure:
```yaml
radarr:
  <instance_name>:
    base_url: <existing>
    api_key: <existing>
    quality_definition:
      type: movie
    quality_profiles:
      - trash_id: <id>
        name: <existing name>
        reset_unmatched_scores:
          enabled: true
    custom_formats:
      - trash_ids:
          - <id> # comment
        assign_scores_to:
          - name: <profile name>

sonarr:
  <instance_name>:
    base_url: <existing>
    api_key: <existing>
    quality_definition:
      type: series
    quality_profiles:
      - trash_id: <id>
        name: <existing name>
        reset_unmatched_scores:
          enabled: true
    custom_formats:
      - trash_ids:
          - <id> # comment
        assign_scores_to:
          - name: <profile name>
```

## Validation Commands

### Native install
```bash
recyclarr config list
recyclarr sync --log debug
```

### Docker container
```bash
docker ps
docker exec -it recyclarr recyclarr config list
docker exec -it recyclarr recyclarr sync --log debug
```

If the container name differs:
```bash
docker exec -it <container-name> recyclarr sync --log debug
```

## Adoption Handling

### Expected adoption error
If sync fails with:
```text
Quality profile '<name>' cannot be synced because a profile with that name already exists.
To adopt the existing profile, run: recyclarr state repair --adopt
```

Run:
```bash
recyclarr state repair --adopt
recyclarr sync
```

Docker:
```bash
docker exec -it recyclarr recyclarr state repair --adopt
docker exec -it recyclarr recyclarr sync
```

Successful adoption looks like:
```text
quality profiles
└── Adopted
State saved
State repair: succeeded
```

Then rerun:
```bash
docker exec -it recyclarr recyclarr sync
```

Successful sync looks like:
```text
Legend: ✓ ok · ~ partial · ✗ failed · -- skipped
Custom Formats ✓
Quality Profiles ✓
Quality Sizes ✓
```

`Media Naming` and `Media Mgmt` shown as `-- skipped` are not errors if those sections are not configured.

## Docker Compose Notes
If using Docker Compose, environment variables should use v8 names:
```yaml
services:
  recyclarr:
    image: ghcr.io/recyclarr/recyclarr:latest
    container_name: recyclarr
    environment:
      - RECYCLARR_CONFIG_DIR=/config
    volumes:
      - ./recyclarr:/config
```

Do not use:
```yaml
- RECYCLARR_APP_DATA=/config
```

## Common Mistakes

### Mistake: Removing name before adoption
Bad first-sync migration:
```yaml
quality_profiles:
  - trash_id: 2b90e905c99490edc7c7a5787443748b
```

If the existing profile is named `HD Bluray + WEB (OTON)`, this can create a duplicate or fail adoption.

Correct first-sync migration:
```yaml
quality_profiles:
  - trash_id: 2b90e905c99490edc7c7a5787443748b
    name: HD Bluray + WEB (OTON)
```

### Mistake: Converting top-level quality_profiles to assign_scores_to
Bad:
```yaml
assign_scores_to:
  - trash_id: d1d67249d3890e49bc12e275d989a7e9
```

Correct:
```yaml
quality_profiles:
  - trash_id: d1d67249d3890e49bc12e275d989a7e9
```

Only nested custom format score targets use `assign_scores_to`.

### Mistake: Keeping removed template includes
Bad:
```yaml
include:
  - template: sonarr-v4-custom-formats-web-1080p
```

Correct:
```yaml
quality_profiles:
  - trash_id: 72dae194fc92bf828f32cde7744e51a1 # WEB-1080p
    name: WEB-1080p
    reset_unmatched_scores:
      enabled: true
```

### Mistake: Mismatched profile names
If `assign_scores_to` references `HD Bluray + Web (OTON)` but the top-level profile is `HD Bluray + WEB (OTON)`, sync can fail or scores can target the wrong profile. Normalize exact casing and spelling.

## Output Requirements
When completing a conversion:
- Provide the complete converted YAML file
- State which v7 constructs were removed
- State which guide-backed profiles replaced them
- State which manual custom formats were retained
- State whether profile adoption is required
- Provide exact Docker/native commands for validation

## Minimal Final User Instructions
After handing over the converted config, give these commands:

```bash
docker exec -it recyclarr recyclarr sync --log debug
```

If profile adoption error occurs:
```bash
docker exec -it recyclarr recyclarr state repair --adopt
docker exec -it recyclarr recyclarr sync
```

## Version Notes
This skill targets Recyclarr v8.x. Recyclarr v9 may change adoption behavior. Always check the current upgrade guide before applying this skill to a different major version.
