# Linking
> dyld library not loaded
http://stackoverflow.com/questions/17703510/dyld-library-not-loaded-reason-image-not-loaded
use otool -L exe to find the dylib is in the correct location
install_name_


if otool -L only show the name of xxxx.dylib it means we can just copy the depend xxx.dylib to the exe directly