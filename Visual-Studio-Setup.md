# Building and How to Install the PFX Key

During the build process, the CrmAdo assemblies are first delay signed using the "Key.snk" file present in the project.

They are then re-signed, by referencing a particular key container name: `VS_KEY_ABAB1234ABAB1234`

In order for this to work:

1. The "Key.pfx" file must be installed into a key container named `VS_KEY_ABAB1234ABAB1234` on the machine you are building from.
2. The "Key.snk" file in the project, must be the public key that was extracted from the "Key.pfx" file.

## Step 1 - Install Key.pfx
Install the "Key.pfx" file onto the machine you are building from using the following command:

`sn -i pathtopfxfile\Key.pfx VS_KEY_ABAB1234ABAB1234`

You will be prompted for the password as Key.pfx is password protected. 

### If you do not know the password
_If you do not know the password then you will need to create a new Key.pfx, and a new Key.snk.

1. From the project properties page in Visual Studio, under the "Signing" tab, where is says "choose a strong named key file", select "New" from the drop down. Create a new password protected key file.

2. Run `sn.exe -p yournew.pfx Key.snk` to extract the public key to a file named `Key.snk`

3. Make sure the project is now being signed with your new Strongly named key file, and also replace the existing Key.snk file with your new one.

4. Run `sn -i pathtoyourpfxfile\Key.pfx VS_KEY_ABAB1234ABAB1234` to install your new pfx key file into the key container named `VS_KEY_ABAB1234ABAB1234`._

Once you have done this, you should be able to build the project.