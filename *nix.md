# display(s)

##wayland vs x11

* from #49  and more specifically [here](https://github.com/genidma/teatime-accessibility/issues/49#issuecomment-3499139639)
* **screen recorders typically do not like wayland**

### steps to get machine to boot into x11 are below

 go to `/etc/gdm3`

`sudo vi custom.conf`

uncomment (See below), save file and reboot | After the reboot, the machine will automatically reboot in x11.

change from
`#WaylandEnable=false`

change to
`WaylandEnable=false`

after reboot

`echo $XDG_SESSION_TYPE`
 
and the output will be

`x11`

### steps to get machine to boot back again into wayland

see [here](https://github.com/genidma/teatime-accessibility/issues/49#issuecomment-3499443470)