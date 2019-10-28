* GCOV build flags: `-ftest-coverage -fprofile-arcs`
* Create binary file to detect changes to binary: `objcopy -O binary "${ProjName}.${BuildArtifactFileExt}" "${ProjName}.bin"`
* GCOV add-in (Linux Tools repo): https://help.eclipse.org/luna/topic/org.eclipse.linuxtools.gcov.docs/Linux_Tools_Project/GCov/User_Guide/User-Guide.html?cp=24

