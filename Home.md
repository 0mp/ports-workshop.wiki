# FreeBSD Ports workshop wiki

* [FreeBSD Porter's Handbook](https://www.freebsd.org/doc/en_US.ISO8859-1/books/porters-handbook/book.html)
* [List of tasks for first timers that was prepared for the workshop](https://wiki.freebsd.org/MateuszPiotrowski/Ports/Workshop) 
* [VBox Shared Folders on FreeBSD Guest Error Out ](https://github.com/hashicorp/vagrant/issues/8884)

## Cheat sheet

Here are some handy commands you can use on provided FreeBSD machine:

* Start a graphical session: `startxfce4`

### Modifying an existing port

The easiest way is to grab a copy of the port we want to update:

```bash
sudo cp -a /usr/ports/category/portname ~/
```
