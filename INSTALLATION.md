
From 2.0 release amber is now supported on all major platforms !

<table>
    <tr>
        <th>Operative system</th>
        <th> Tested Version </th>
    </tr>
    <tr>
        <td>Ubuntu</td>
        <td> 16.04\16.10\17.04\17.08 </td>
    </tr>
    <tr>
        <td>Kali linux</td>
        <td> 2018.1\2017.1 </td>
    </tr>
    <tr>
        <td>Manjaro</td>
        <td> * </td>
    </tr>
    <tr>
        <td>Arch Linux</td>
        <td> * </td>
    </tr>
    <tr>
        <td>Black Arch</td>
        <td> * </td>
    </tr>
    <tr>
        <td>Debian</td>
        <td> 9.2 </td>
    </tr>
    <tr>
        <td>MacOS</td>
        <td> Sierra </td>
    </tr>
</table>


***DEPENDENCIES***

- [go](https://golang.org/dl/)
- [NASM](https://www.nasm.us/)

On *nix systems both of the dependencies can be installed with OS packet managers. (APT/PACMAN/YUM)


Get one of the pre-build release [here](https://github.com/egebalci/amber/releases). Or get it with following alternatives.

***GO (suggested)***
```
go get github.com/egebalci/amber
```

***BLACKARCH INSTALL***     
```
sudo pacman -S amber
```

***DOCKER INSTALL***

[![Docker](http://dockeri.co/image/egee/amber)](https://hub.docker.com/r/egee/amber/)

```
docker pull egee/amber
docker run -it egee/amber
```