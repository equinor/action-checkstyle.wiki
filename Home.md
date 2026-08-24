# General

This is information wiki page.

# How to update fork from upstream

* repository: `git@github.com:dbelyaev/action-checkstyle.git`
* fork: `git@github.com:equinor/action-checkstyle.git`

```shell
# clone fork
git clone git@github.com:equinor/action-checkstyle.git

# switch to repo dir
cd action-checkstyle

# add upstream remote
git remote add upstream git@github.com:dbelyaev/action-checkstyle.git

# update (full rebase and push tags)
git fetch upstream
git rebase upstream/master
git push --force
git push -f --tags
```

You are done!

# How to sync releases from upstream to fork?

By design, GitHub does not sync the **Releases** tab or asset binaries when you update or fetch from a forked repository. 

This automated script uses the **GitHub CLI (`gh`)** to inspect the upstream repository, find missing versions, and copy over the tags, notes, and compiled asset binaries (.zip, .exe, etc.) directly into your fork.

## Prerequisites

1. Install the [GitHub CLI](https://github.com).
2. Authenticate the CLI with your GitHub account:
   ```bash
   gh auth login
   ```

## The Sync Script (`sync_releases.sh`)

Create a file named `sync_releases.sh` in your project folder, paste the code below, and update the `UPSTREAM` and `FORK` configurations at the top.

```bash
#!/usr/bin/env bash

# Exit immediately if a command exits with a non-zero status
set -e

# ==========================================
# CONFIGURATION
# ==========================================
# Replace these with the actual repository names
UPSTREAM="dbelyaev/action-checkstyle"
FORK="equinor/action-checkstyle"

# Set to true if you want to copy files (.zip, .exe, etc.). Set to false for just text/tags.
COPY_ASSETS=true 
# ==========================================

echo "=============================================="
echo "Checking upstream releases: $UPSTREAM"
echo "Targeting your fork:        $FORK"
echo "=============================================="

# 1. Fetch the 10 latest release tags from the upstream repository
upstream_tags=$(gh api "repos/$UPSTREAM/releases" --jq '.[].tag_name' | head -n 10)

if [ -z "$upstream_tags" ]; then
    echo "No releases found in upstream repository."
    exit 0
fi

# Create a temporary directory for downloading assets if enabled
TEMP_DIR=$(mktemp -d)
trap 'rm -rf "$TEMP_DIR"' EXIT

# 2. Loop through upstream releases
for tag in $upstream_tags; do
    echo "----------------------------------------------"
    echo "Processing upstream tag: $tag"
    
    # Check if this release already exists in your fork
    if gh api "repos/$FORK/releases/tags/$tag" >/dev/null 2>&1; then
        echo "✅ Release $tag already exists in your fork. Skipping."
        continue
    fi

    echo "🆕 New release detected! Fetching data from upstream..."
    
    # Get metadata from upstream release using native GitHub CLI parsing
    release_json=$(gh api "repos/$UPSTREAM/releases/tags/$tag")
    name=$(echo "$release_json" | gh auth status --hostname github.com 2>&1 >/dev/null; echo "$release_json" | gh api "repos/$UPSTREAM/releases/tags/$tag" --jq '.name // empty')
    body=$(gh api "repos/$UPSTREAM/releases/tags/$tag" --jq '.body // empty')
    draft=$(gh api "repos/$UPSTREAM/releases/tags/$tag" --jq '.draft')
    prerelease=$(gh api "repos/$UPSTREAM/releases/tags/$tag" --jq '.prerelease')
    target=$(gh api "repos/$UPSTREAM/releases/tags/$tag" --jq '.target_commitish')


    # Fallback to tag name if title/name is empty
    [ -z "$name" ] && name="$tag"

    # Create the release base metadata in your fork
    echo "Creating release structure in fork..."
    gh api "repos/$FORK/releases" \
      -f tag_name="$tag" \
      -f target_commitish="$target" \
      -f name="$name" \
      -f body="$body" \
      -F draft="$draft" \
      -F prerelease="$prerelease" > /dev/null

    # 3. Handle binary asset transfer if enabled
    if [ "$COPY_ASSETS" = true ]; then
        echo "Checking for asset files to copy..."
        
        # Clear temp directory for this specific tag
        rm -rf "${TEMP_DIR:?}/*"
        
        # Download all assets from upstream release to local machine temp folder
        # (Fails gracefully if no assets exist)
        gh release download "$tag" -R "$UPSTREAM" -D "$TEMP_DIR" --clobber || true
        
        # Check if files were actually downloaded
        if [ "$(ls -A "$TEMP_DIR")" ]; then
            echo "Uploading files to your fork release..."
            # Upload files using wildcard selection from the temp folder
            gh release upload "$tag" "$TEMP_DIR"/* -R "$FORK" --clobber
            echo "Successfully copied all asset binaries."
        else
            echo "No custom assets found on this release."
        fi
    fi

    echo "🎉 Successfully synced release $tag!"
done

echo "=============================================="
echo "All releases evaluated and synchronized!"
echo "=============================================="
```

## How to Run It

1. Make the script executable:
   ```bash
   chmod +x sync_releases.sh
   ```
2. Execute the script from your terminal:
   ```bash
   ./sync_releases.sh
   ```
