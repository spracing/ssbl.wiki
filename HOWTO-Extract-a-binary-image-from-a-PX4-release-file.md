# Why

Currently the PX4 releases with a .px4 file extension are in a special format and not suitable for directly flashing to a flight controller.  `.px4` files are JSON formatted.

To extract the binary image suitable for flashing via DFU the following script can be used.

```
#! /bin/sh

SOURCE=$1
BASE_NAME=$(echo "$SOURCE" | cut -f 1 -d '.')
IMAGE_NAME=$BASE_NAME-image
EXPECTED_IMAGE_SIZE=`cat $SOURCE | grep -zoP '"image_size":\s*\K[^\s,]*(?=\s*,)' | tr -d '\000'`

cat $SOURCE | grep -zoP '"image":\s*\K[^\s,]*(?=\s*,)' | tr -d '"\000' > $IMAGE_NAME.base64
base64 --decode < $IMAGE_NAME.base64 > $IMAGE_NAME.zlib
printf "\x1f\x8b\x08\x00\x00\x00\x00\x00" |cat - $IMAGE_NAME.zlib | gzip -dc > $IMAGE_NAME.bin
echo "Ignore expected EOF message"

ls -al $IMAGE_NAME.bin

ACTUAL_IMAGE_SIZE=$(stat -c%s "$IMAGE_NAME.bin")
echo "Expected size: $EXPECTED_IMAGE_SIZE"

if [ $ACTUAL_IMAGE_SIZE -eq $EXPECTED_IMAGE_SIZE ];
then
        echo "Success"
else
        echo "Failure.  Expected image size: $EXPECTED_IMAGE_SIZE, Actual image size: $ACTUAL_IMAGE_SIZE"
fi;
```

Example log using the file from the PX4 v1.11.3 release here: https://github.com/PX4/PX4-Autopilot/releases/tag/v1.11.3

```
$ ls -al
total 920
drwxrwx---+ 1 Hydra None      0 Feb 16 13:55 .
drwxrwx---+ 1 Hydra None      0 Feb 16 14:38 ..
-rwxrwx---+ 1 Hydra None 934023 Feb 16 13:50 spracing_h7extreme_default.px4

$ ../extract.sh spracing_h7extreme_default.px4

gzip: stdin: unexpected end of file
Ignore expected EOF message
-rw-rw-r--+ 1 Hydra None 1893416 Feb 16 14:38 spracing_h7extreme_default-image.bin
Expected size: 1893416
Success

$ ls -al
total 4268
drwxrwx---+ 1 Hydra None       0 Feb 16 14:38 .
drwxrwx---+ 1 Hydra None       0 Feb 16 14:38 ..
-rwxrwx---+ 1 Hydra None  934023 Feb 16 13:50 spracing_h7extreme_default.px4
-rw-rw-r--+ 1 Hydra None  873284 Feb 16 14:38 spracing_h7extreme_default-image.base64
-rw-rw-r--+ 1 Hydra None 1893416 Feb 16 14:38 spracing_h7extreme_default-image.bin
-rw-rw-r--+ 1 Hydra None  654961 Feb 16 14:38 spracing_h7extreme_default-image.zlib
```
