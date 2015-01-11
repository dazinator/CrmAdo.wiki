# Install the PFX Key

The CrmAdo assemblies are signed using a "Key.pfx" file.

If you know the password, you can install "Key.pfx" onto your machine, or the build machines.

If you don't know the password, you must generate a new key (see project property pages in VS) and install that one.

**Important:** You must install the pfx key file using sn.exe command line utility so that you can explicitly name the container that the key file is installed to. This is because there are MSBUILD scripts that use this container name. To do this you need to run:

`sn -i myPfxFile VS_KEY_ABAB1234ABAB1234`

`VS_KEY_ABAB1234ABAB1234` is the container name that is used in the MSBuild targets that run After Build of the CrmAdo project. These scripts perform an ILMERGE and delay signing, one the merged assembly is output, the merged assembly is re-signed using sn.exe -Rsa command, and the keycontainer name is used explicitly (VS_KEY_ABAB1234ABAB1234) - this allows the build the sign the assemblies without prompting for the password every time.

