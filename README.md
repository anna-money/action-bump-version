# Bump Version

Gets the latest release version and increases it.

## Input Variables

- **token** (`string`, required) - The GitHub token.
- **mode** (`calver|semver`, optional) - The version format: `calver` for `2022.146`, `semver` for `0.146.0` (default:
  `calver`). `semver` bumps the minor part.
- **with_month** (`true|false`, optional) - Add the month number as a second part of the `calver` tag (e.g. 2022.5.10) (
  default: `false`).
- **add_tag** (`true|false`, optional) - Add a tag to the commit (default: `true`).

The action fails if the commit already has a tag. It does not check out the repository.

## Examples

### Example workflow to release a new version with auto-incrementing version number

```yaml
    - uses: anna-money/action-bump-version@master
      id: bump
      with:
        token: ${{ secrets.GITHUB_TOKEN }}
        with_month: false
        add_tag: false
    - run: echo ${{ steps.bump.outputs.new_tag }}
    - run: echo ${{ steps.bump.outputs.old_tag }}

```
