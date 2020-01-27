Technically there is no key recording software from IguanaWorks.  But the igclient has a receive mode that will display the pulses/spaces it receives, and you can output that to a text file, do some editing, and have a key file the igclient can send.

There are some sample keys from a Spectrum URC1056A03 remote, and if you want to try them with your set top box you can. Just copy the files in `examples/keys/` to `data/keys`.

## Running igclient
**On Windows:**<br />
The Iguanaworks installer doesn't add the application directory to the path, so the easiest thing to do is cd to the right directory and then run the client from there.
```
cd "C:\Program Files(x86)\IguanaIR\"
igclient.exe
```

**All Other Platforms**<br />
`igclient`

For the remainder of this page, I'll use `igclient`, so if you're on Windows, just add `.exe` to any of the commands below.

## Recording Raw IR Stream
Have your remote ready to do key presses and make sure you can actually point at the IR reciever on the transceiver.  Once you're ready:

`igclient --receiver-on --sleep 3 > home/pi/staging/KEY_THENAME.txt`

Everything after the > is up to you.  You need somewhere you can store the generated files temporarily.  Repeat this for every key you want to record.  If your recording the numeric digits, I recommend naming them as KEY_0.txt, KEY_1.txt, etc.  That's the default iguana-blaster is expecting (although you can change that in the settings).

## Editing the Files to Create a Key File
Once you've recorded a bunch of keys, you're going to have to edit each file.  Each file
is going to look something like this:

```
receiver on: success
  space: 152917
received 1 signal(s):
  space: 152917
received 1 signal(s):
  space: 152917
received 1 signal(s):
  space: 152917
received 1 signal(s):
  space: 114688
received 2 signal(s):
  space: 16042
  pulse: 2730
received 6 signal(s):
  pulse: 576
  space: 3328
  pulse: 917
  space: 2410
  pulse: 917
  space: 2410
received 7 signal(s):
  pulse: 917
  space: 704
  pulse: 917
  space: 2410
  pulse: 896
  space: 2410

etc.
```

You need to go through and delete any line that doesn't start with pulse or space. You probably only need to do the first 100 or so lines, as when we're done you're going to have a 47 line long file.  Once you've done that, remove the two spaces at the beginning of each line and remove the colons after space and pulse.

Now to find the actual key code.  Look for the first pulse entry.  That's the beginning of the key code.  You can delete everything before that.  Now look for a space that's AFTER the beginning of the key code that's pretty large (probably over 20000).  The pulse just before that is the end of the key code. If you deleted everything before the first pulse, that last pulse should be at (or at least around) line 47.  Save that file in the iguana-blaster `data/keys` directory.  It should look like this when you're done:

```
pulse 3370
space 3264
pulse 917
space 2410
pulse 917
space 2410
pulse 917
space 704
pulse 917
space 2410
pulse 917
space 2410
pulse 917
space 2410
pulse 917
space 704
pulse 917
space 725
pulse 917
space 2410
pulse 917
space 2410
pulse 917
space 704
pulse 917
space 725
pulse 917
space 704
pulse 917
space 2410
pulse 917
space 704
pulse 917
space 725
pulse 896
space 725
pulse 917
space 2410
pulse 917
space 2410
pulse 896
space 725
pulse 917
space 704
pulse 917
space 2410
pulse 917
```

## Testing Your Key Files
If you want to test your key, you can use igclient:

`igclient --send /path/to/iguana_blaster/data/keys/KEYNAME.txt`

If all went well you should get `success` back from igclient.  And if you have the IR blaster in place, you will probably notice your device do something.  When testing the digit keys, I turned on the TV and then watched to see if I got the beginning of a channel change on my cablebox.

That's it.  I don't think it's that hard, but it is kind of tedious.  I wish the IguanaWorks folks had a tool that would generate the pulse files for me, but at least this gets the job done.