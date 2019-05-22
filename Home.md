# VirtualBox (VBox) Image Building Notes

* Before exporting the image from VirtualBox, rename the IDE or SATA Controller to `<TYPE> Controller` (That's `IDE Controller` or `SATA Controller` with a space between the words. Packer expects this as the controller name, as it's how image built with Packer will be named.
