Welcome to the K6BSD (FreeBSD) md380tools wiki!

Just using this as a quick note space for running md380tools on FreeBSD.

Biggest issue is that the USB stack isn't setting the configuration of the device, and calling device.set_configuration from the python script doesn't seem to help.  As a workaround, running the command `usbconfig -u 0 -a 7 set_config 0` where the -u and -a are modified accordingly allows it to work.

Likely this will need a patch in the kernel, but implementing a workaround in the scripts would be nice.

In devd.conf:

    # Tytera MD-390 and related radios
    notify 200 {
            match "system"          "USB";
            match "subsystem"       "DEVICE";
            match "type"            "ATTACH";
            match "vendor"          "0x0483";
            match "product"         "0xdf11";
            action "/usr/sbin/chown root:wheel /dev/$cdev && /bin/chmod 0660 /dev/$cdev && usbconfig -d $cdev set_config 0
";
    };
