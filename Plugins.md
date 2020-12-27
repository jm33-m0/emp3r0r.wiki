For emp3r0r, there's actually no plugin interface.

But since everyone likes adding features to meet their own needs, I came up with this "plugin system":

# vaccine

## what?

Yeah I know, dumb name, but I wrote emp3r0r in year 2020, right? Let's hope it will help you in your red teaming works, just like the vaccines might

`vaccine` is one of the built-in modules in emp3r0r, you can use it like `use vaccine`, then select an agent to `run`

`vaccine` contains some statically-linked binaries for x86_64 linux, such as `bash`, `busybox`, `nmap`, `socat`, `nano`...

You can find its own repo [here](https://github.com/jm33-m0/static-bins/tree/main/vaccine)

As a plugin system, `vaccine` supports custom binaries (or scripts, you name it), just add your files to `utils.zip` and put it under `/tmp/emp3r0r/www/`

## How to

### Add your files

Existing binaries can be found in the [repo](https://github.com/jm33-m0/static-bins/tree/main/vaccine), if you want to add your own:

- They better be bash scripts, since `bash` is already configured in `vaccine`
- Or other binaries, make sure they work on your target system
- Remember all the files here are automatically added to `PATH` variable of emp3r0r's `bash` shell
- `emp3r0r` has nothing to do with these files, it just put them there

### Package them

Take a look at `build.sh` in [https://github.com/jm33-m0/static-bins/tree/main/vaccine](https://github.com/jm33-m0/static-bins/tree/main/vaccine)

### Use

- Put `utils.zip` under `/tmp/emp3r0r/www/` directory, on CC server
- In `emp3r0r` console: `use vaccine`, `target <index>`, `run`
- If it succeeds, `use interactive_shell`, `run`, `bash`
- Try `nmap` (or anything else you have added)?
