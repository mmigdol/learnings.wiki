Wondering why I get font warnings like this in my log.  I hate random warnings and errors and when I have time here and there I try to get rid of them.  Oftentimes, these searches lead to a better understanding of all of the components involved.

```
[     6.061] (WW) The directory "/usr/share/fonts/X11/cyrillic" does not exist.
[     6.061] (WW) The directory "/usr/share/fonts/X11/100dpi/" does not exist.
[     6.061] (WW) The directory "/usr/share/fonts/X11/75dpi/" does not exist.
[     6.061] (WW) The directory "/usr/share/fonts/X11/100dpi" does not exist.
[     6.061] (WW) The directory "/usr/share/fonts/X11/75dpi" does not exist.
```

Also not sure if I "should" have these fonts and don't, or if something incorrectly added them to my font path somewhere, and nothing is actually using them.

So, what is looking for fonts here?   Not knowing anything about the X11 font system, I started off [here](https://en.wikibooks.org/wiki/Guide_to_X11/Fonts).  

[/usr/bin/X11]> grep -ri /usr/share/fonts/X11`
Binary file Xephyr matches
Binary file Xwayland matches
dh_installxfonts:	foreach my $parentdir ("$tmp/usr/share/fonts/X11/") {


`fc-list` doesn't include them.
They are not in /etc/fonts/fonts.conf
Searching elsewhere in /etc doesn't show them.

I'm running [LightDM](https://wiki.ubuntu.com/LightDM).  Not sure if this error is specific to lightdm or not.
No reference in /usr/share/lightdm

`grep -ril --exclude-dir "*cache*" --exclude-dir "*google-chrome*" cyrillic ~/.*` 
shows a bunch of references in various flatpaks, but, in retrospect, this error is generated before I login, right?  So dotfiles should not matter.  I'll try checking log BEFORE i log in...yep, confirmed.

So two thoughts... one is I could try a console login and start X manually, debug from there.  Other is to enable more verbose logging.  Let's try the latter.

Stumbled on [this post](https://superuser.com/questions/1324258/understanding-where-x11-fonts-come-from) which pointed me to the "core bitmap fonts" packages.  Installing them got rid of the warning, but I'm still curious as to what as requesting them.

`xset q | grep -i font`
> Font Path:
>   /usr/share/fonts/X11/misc,/usr/share/fonts/X11/cyrillic,/usr/share/fonts/X11/100dpi/:unscaled,/usr/share/fonts/X11/75dpi/:unscaled,/usr/share/fonts/X11/Type1,/usr/share/fonts/X11/100dpi,/usr/share/fonts/X11/75dpi,built-ins

These persist even if I remove the packages... 

I often mix and match various parts of disributions, so wonder if that could be part of the problem?  I could always try a clean install in a VB to see if this is distribution-specific.

https://www.reddit.com/r/archlinux/comments/16lr9e/what_do_i_need_xorgfontsdpi_for/

grep -ri /usr/share/fonts/X11
Binary file Xephyr matches
Binary file Xwayland matches
dh_installxfonts:	foreach my $parentdir ("$tmp/usr/share/fonts/X11/") {

strings Xorg | grep share
PixmapUnshareSlavePixmap
/usr/share/fonts/X11/misc,/usr/share/fonts/X11/cyrillic,/usr/share/fonts/X11/100dpi/:unscaled,/usr/share/fonts/X11/75dpi/:unscaled,/usr/share/fonts/X11/Type1,/usr/share/fonts/X11/100dpi,/usr/share/fonts/X11/75dpi,built-ins

Ah.... it's built into the Xorg binary!
Download the source with: apt source xorg `
The changelog has: 
    + Update the font paths for misc, cyrillic, Type1, 100dpi, and 75dpi fonts
      to be /usr/share/fonts/X11 rather than /usr/lib/X11/fonts

So it turns out this is a hard-coded compile configuration setting, which for Debian is:
debian/rules.flags:	--with-default-font-path="/usr/share/fonts/X11/misc,/usr/share/fonts/X11/cyrillic,/usr/share/fonts/X11/100dpi/:unscaled,/usr/share/fonts/X11/75dpi/:unscaled,/usr/share/fonts/X11/Type1,/usr/share/fonts/X11/100dpi,/usr/share/fonts/X11/75dpi,built-ins" \

So really I think that the mistake is that the package should include these fonts as dependencies.