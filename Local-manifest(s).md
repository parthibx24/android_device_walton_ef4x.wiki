> local manifest should be saved on `.repo/local_manifests` and named as `ef4x.xml`

Local Manifest of Lineage 13.0
   ```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
	<project path="external/stlport" name="LineageOS/android_external_stlport" remote="github" revision="cm-13.0"/>
	<project path="bootable/recovery" name="Parthib24/android_bootable_recovery-twrp_sprd" remote="github" revision="android-8.0"/>
	<project path="external/busybox" name="LineageOS/android_external_busybox" revision="cm-13.0" />
	<project path="device/walton/ef4x" name="Parthib24/android_device_walton_ef4x" remote="github" revision="cm-13.0"/>
	<project path="vendor/sprd" name="Parthib24/android_vendor_sprd" remote="github" revision="cm-13.0"/>
</manifest>
   ```