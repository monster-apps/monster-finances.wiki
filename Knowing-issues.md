
## Mac M1 

If you see the error:

```sh
WARNING: CocoaPods requires your terminal to be using UTF-8 encoding.
        Consider adding the following to ~/.profile:

        export LANG=en_US.UTF-8 # it didn't work in my case
```

Try to add the following code in your .bashrc or .zshrc profile:
``` sh
export LC_ALL=en_US.UTF-8
```