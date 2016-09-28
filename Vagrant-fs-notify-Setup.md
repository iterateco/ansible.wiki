Vagrant file-watching woes begone!

### Installation
- Install the latest Vagrant version (1.86)
- If you haven’t in a long time, you may need to update VirtualBox as well. I’m using 5.0.26 r108824
- `vagrant box update` (Not sure if this was necessary, but it didn’t hurt)
- `vagrant plugin install vagrant-fsnotify`

### Update VagrantFile
```
config.vm.synced_folder "../", SYNC_PATH, nfs: true, fsnotify: true, exclude: ["tmp", "log"]
```
- I don't know if we still need `nfs: true`, or if it's redundant.
- The `excludes` list isn't comprehensive, but it cut the chatter for me.

### Usage
- Reboot your vagrant instance
- `vagrant fsnotify`

### Thoughts
This can easily blow up if a ton of files are changed at once. Ideally we'd use nfs for most directories, and fsnotify only for files that need to be watched. I don't know how to configure Vagrant synced folders like that.

### Official Documentation
https://github.com/adrienkohlbecker/vagrant-fsnotify