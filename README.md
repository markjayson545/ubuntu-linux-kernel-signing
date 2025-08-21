# Kernel Module Signing

This guide provides the steps to sign a kernel module for use with UEFI Secure Boot.

1.  **Create an OpenSSL configuration file.**

    Create a file named `openssl.cnf` with the following content. Remember to replace the placeholder values (e.g., `<Country Code>`) with your own information.

    ```ini
    # This definition stops the following lines failing if HOME isn't defined.
    HOME                    = .
    RANDFILE                = $ENV::HOME/.rnd
    [ req ]
    distinguished_name      = req_distinguished_name
    x509_extensions         = v3
    string_mask             = utf8only
    prompt                  = no
    
    [ req_distinguished_name ]
    countryName             = <Country Code>
    stateOrProvinceName     = <Province Name>
    localityName            = <City Name>
    0.organizationName      = <Organization Name>
    commonName              = Secure Boot Signing Key
    emailAddress            = <Email Address>
    
    [ v3 ]
    subjectKeyIdentifier    = hash
    authorityKeyIdentifier  = keyid:always,issuer
    basicConstraints        = critical,CA:FALSE
    extendedKeyUsage        = codeSigning,1.3.6.1.4.1.311.10.3.6
    nsComment               = "OpenSSL Generated Certificate"
    ```

2.  **Generate the private key and public certificate.**

    This command creates a private key (`MOK.priv`) and a public certificate (`MOK.der`).

    ```bash
    openssl req -config ./openssl.cnf \
            -new -x509 -newkey rsa:2048 \
            -nodes -days 36500 -outform DER \
            -keyout "MOK.priv" \
            -out "MOK.der"
    ```

3.  **Enroll the public key.**

    Import the generated public key (`MOK.der`) into the Machine Owner Key (MOK) list.

    ```bash
    sudo mokutil --import MOK.der
    ```

4.  **Set an enrollment password.**

    You will be prompted to enter your password. This password is required only once during the next reboot to confirm the key enrollment.

5.  **Reboot your system.**

    Upon rebooting, the MOKManager EFI utility will launch before the operating system loads.

6.  **Confirm enrollment in MOKManager.**

    In the MOKManager interface:
    -   Select "Enroll MOK".
    -   Choose "Continue" to proceed with enrollment.
    -   Confirm enrollment by selecting "Yes".
    -   Enter the password you created in step 4.
    -   Select "Reboot" to restart the system.

7.  **Verify the key enrollment.**

    After rebooting, you can confirm that your key has been successfully enrolled by running:

    ```bash
    mokutil --list-enrolled
    ```

8.  **Convert the certificate to PEM format.**

    The `sbsign` utility requires the certificate to be in PEM format.

    ```bash
    openssl x509 -in MOK.der -inform DER -outform PEM -out MOK.pem
    ```

9.  **Sign the kernel module.**

    Use your private key (`MOK.priv`) and the PEM certificate (`MOK.pem`) to sign your EFI binary.

    ```bash
    sbsign --key MOK.priv --cert MOK.pem --output my_binary.efi.signed my_binary.efi
    ```

10. **Verify the signed kernel module.**

    After signing the kernel module, you can verify the signature using the `sbverify` utility.

    ```bash
    sbverify --cert MOK.pem my_binary.efi.signed
    ```

# Additional Notes

-   The binaries can be found in the /boot/vmlinux-<kernel_version> directory.
-   Make sure to update initramfs after signing the kernel module and grub configuration.
    ```bash
    # To regenerate the initramfs and update grub
    update-initramfs -u
    update-grub
    ```

Congratulations! You have successfully signed your kernel module for use with UEFI Secure Boot and can now use it with Secure Boot enabled.