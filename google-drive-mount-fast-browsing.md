# Mount Google Drive for Fast Browsing

Mount Google Drive as a local folder with rclone, and make browsing instant — without downloading everything to disk.

## The problem

Google Drive on the web can be slow when the network path to Google is slow: every request takes seconds, and a folder view fires dozens of requests. Mounting the drive with rclone can feel slow too, but often the bottleneck is not the network — it is the desktop fighting the mount.

## Why a fresh mount feels slow

Three desktop behaviors hurt a FUSE mount:

1. **The file indexer scans it.** On GNOME, Tracker3 indexes `$HOME` recursively by default. If the drive is mounted under `$HOME`, the indexer walks the entire remote tree and hammers the Drive API.
2. **The file manager generates thumbnails.** Nautilus treats a FUSE mount as a local disk and tries to generate thumbnails for every video and image it sees, pulling file data over the network.
3. **No directory cache.** Without a long directory cache time, every folder open re-lists from the remote.

Fix those three and browsing becomes instant. The remaining limit is raw download throughput, which no mount option can fix.

## The fix

### 1. Mount outside your home directory

Mount under `/mnt`, not under `$HOME`, so the indexer never walks it.

```bash
mkdir -p /mnt/mydrive
rclone mount mydrive: /mnt/mydrive \
  --vfs-cache-mode minimal \
  --dir-cache-time 72h \
  --attr-timeout 72h \
  --poll-interval 5m \
  --vfs-fast-fingerprint \
  --daemon
```

Replace `mydrive:` with the name of your own rclone remote. If `--daemon` fails on your system, run the mount in the background with `nohup` instead.

### 2. Turn off thumbnails

Tell the file manager never to generate thumbnails. You lose preview images in the folder view; you gain a mount that does not choke.

```bash
gsettings set org.gnome.nautilus.preferences show-image-thumbnails 'never'
```

### 3. Exclude the mount from the indexer

Add the mount path to the indexer's ignored directories, in case it ever gets mounted under a scanned path.

```bash
gsettings set org.freedesktop.Tracker3.Miner.Files ignored-directories "['/mnt/mydrive']"
```

### 4. Pre-warm the directory tree

After mounting, warm the cache once so the first browse is already fast.

```bash
rclone rc vfs/refresh recursive=true _async=true
```

## What to expect

- **Browsing:** instant. Opening a folder with dozens of subfolders takes milliseconds once the tree is cached.
- **Disk use:** almost none. A mount does not download files. Only the file you actually open is fetched, and the cache holds a few megabytes at a time.
- **Playback:** still limited by network throughput. If the download speed is below the video bitrate, streaming will stall. For video, download the file first, then play it locally. A thumbnail gallery or a local index page is a better picker than browsing video files directly.

## What not to do

- Do not use `--vfs-cache-mode full` with a large cache if you do not want files downloaded to local disk. `minimal` keeps the disk footprint near zero.
- Do not mount under `$HOME`. That is what lets the indexer and the thumbnailer attack the mount.
- Do not treat a slow first open as a broken mount. Warm the cache, then measure again.
