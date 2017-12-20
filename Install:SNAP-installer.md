Download the SNAP installer to the desired machine.

The installer requires a secret environment variable to be set before it can
decrypt itself.  You can get this secret from your SparklineData contact.

```bash
export SNAP_SECRET=thisisnottherealsecret
```

First you should choose an appropriate location for installation.  We recommend
installing SNAP in the parent directory of SPARK_HOME (i.e `$SPARK_HOME/..`)

Set the location of the install
```bash
export SNAP_HOME=$SPARK_HOME/../snap
```
Run the installation (this simply decrypts the SNAP directories into the desired location)
```
./snap_installer.sh --target $SNAP_HOME
```
Add SNAP's tools to your PATH
```
export PATH=$PATH:$SNAP_HOME/bin
```

You should now be able to run the `snap-tool` script to initialize and run SNAP.

Go to the Getting Started section of the wiki to initialize SNAP