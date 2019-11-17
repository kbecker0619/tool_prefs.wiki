## GCOV build flags
* `-ftest-coverage -fprofile-arcs`

## GCOV add-in (Linux Tools repo)
* https://help.eclipse.org/luna/topic/org.eclipse.linuxtools.gcov.docs/Linux_Tools_Project/GCov/User_Guide/User-Guide.html?cp=24

## Create binary file to detect changes to binary
* `objcopy -O binary "${ProjName}.${BuildArtifactFileExt}" "${ProjName}.bin"`

## Create map file w/ cross-reference
* `-Wl,-Map="${ProjName}.map",--cref`
* from [here](https://gcc.gcc.gnu.narkive.com/dnfrOhaw/is-there-a-way-to-generate-a-cross-reference-listing-for-a-c-c-program-using-gcc)

