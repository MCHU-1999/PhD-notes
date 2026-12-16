---
notion-id: 4314d8a9-b221-805f-86d3-dda00fda62b2
---
**OS: redhat 9.6**
## File Sync
All three work relative to the Jean Zay `$WORK` folder, and run them **on your PC**.
- **`jzpush`**: code you edit on your PC and run on Jean Zay. Run it every time before you submit a job.
- **`jzpull`**: results, logs and figures coming back.
- **`jzcp`**: one-off uploads, like a dataset tarball or a config file.

---
### `jzpush`: send the folder you're in to Jean Zay
```bash
cd ~/code/building-update
jzpush
```
This sends the contents of `building-update/` to `$WORK/building-update/` on Jean Zay, skipping `.git`, `__pycache__`, `.venv` and so on. The remote folder name always comes from the local folder you're in.
Common uses:
```bash
jzpush -n          # dry run: list what would be sent, send nothing
jzpush             # normal sync (only changed files go)
jzpush --delete    # also remove files on JZ that you deleted locally
jzpush -n --delete # preview the deletions first. Recommended!
```
Any option you add goes straight to rsync.
Make sure you're in the **project root** when you run it. If you run it from `~/Downloads`, it pushes your whole Downloads folder to `$WORK/Downloads/`.
### `jzpull`: bring a folder back from Jean Zay
```bash
cd ~/code/building-update
jzpull building-update/outputs
```
This copies `$WORK/building-update/outputs/` into `./outputs/` in the folder you're in. You give the path **relative to WORK**, and the local folder is named after its last part.
```bash
jzpull building-update/outputs -n           # preview
jzpull building-update/logs --exclude '*.ckpt'   # skip big checkpoints
```
It's meant for **folders**. For a single file, use rsync directly:
```bash
rsync -avhP "jean-zay:$JZ_WORK/building-update/metrics.csv" .
```
### `jzcp`: one-off upload of any file or folder
```bash
jzcp data.tar datasets/        # → $WORK/datasets/data.tar
jzcp ~/Downloads/tiles datasets/   # → $WORK/datasets/tiles/
jzcp config.yaml               # → $WORK/config.yaml  (no 2nd arg = WORK root)
```
The first argument is what to send. The second is where it goes, relative to WORK.
- **End the destination with `/` (`datasets/`) so it's treated as a folder.**
- **The trailing slash on the source changes the result:**
	- `jzcp tiles datasets/` gives `datasets/tiles/...`
	- `jzcp tiles/ datasets/` dumps the *contents* into `datasets/` directly
- **rsync only creates the last folder in the path.** `jzcp x a/b/c/` fails if `a/b/` doesn't already exist on Jean Zay.
- **Unlike the other two, **`**jzcp**`** doesn't pass on extra options** like `-n`.

## Module
### The must loads
```bash
module load anaconda-py3/2024.06
```
### See available modules (and search)
```bash
module avail
module avail cud
```
### List loaded modules
```bash
module list
```
### Show
For example to obtain information about Singularity, simply use the following command:
```bash
module show singularity
```
### Load
`module load cuda/11.8 devtoolset/11 miniconda/3.11`
`module load cuda/11.8`
`module load devtoolset/11`
`module load miniconda/3.11`