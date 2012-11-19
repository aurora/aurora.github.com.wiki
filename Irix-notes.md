This are some notes for configuring a Irix box collected from various sources.

## Howto make \<backspace\> and \<del\> keys work

Edit ~/.profile and add the following lines:

    stty erase ^H

    bind -f ~/.inputrc

The ^H characters must be added by pressing CTRL+V and CTRL+H. Edit or create the file ~/.inputrc and insert the following lines:

    "\e[3~": delete-char

