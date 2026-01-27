# Complete Example

A full working implementation demonstrating all major SBeacon SDK features using Fragment-based architecture with IBFHelper EventsReceiver.

---

## Project Structure

```
app/
├── src/main/
│   ├── java/com/example/sbeacon/
│   │   ├── MyApplication.kt
│   │   ├── MainActivity.kt
│   │   ├── ui/
│   │   │   ├── BeaconListFragment.kt
│   │   │   └── BeaconDetailFragment.kt
│   └── AndroidManifest.xml
```

---

## 1. Application Setup

### MyApplication.kt

```kotlin
package com.example.sbeacon

import android.app.Application
import com.scope.ibeacons.BLEManager
import com.scope.ibeacons.utils.iBFPrefUtil
import com.scope.common.constants.SharedConstants
import com.scope.common.utils.enums.ConfigType
import timber.log.Timber

class MyApplication : Application() {

    companion object {
        lateinit var instance: MyApplication
            private set
    }

    override fun onCreate() {
        super.onCreate()
        instance = this

        // Initialize logging
        if (BuildConfig.DEBUG) {
            Timber.plant(Timber.DebugTree())
        }

        // Configure BLE Framework
        configureBLEFramework()
    }

    private fun configureBLEFramework() {
        with(iBFPrefUtil.getInstance(applicationContext)) {
            requiredBluetoothManagers = listOf("SBeaconManager")
            saveString(SharedConstants.PREFERENCES_CONFIG_TYPE, ConfigType.BLE.name)
        }
    }

    fun startBluetoothService() {
        BLEManager.retrieveInstance(applicationContext).startForegroundBluetoothService()
    }

    fun stopBluetoothService() {
        BLEManager.retrieveInstance(applicationContext).stopForegroundBluetoothService()
    }
}
```

---

## 2. Main Activity

### MainActivity.kt

```kotlin
package com.example.sbeacon

import android.Manifest
import android.bluetooth.BluetoothAdapter
import android.content.pm.PackageManager
import android.os.Build
import android.os.Bundle
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import androidx.core.content.ContextCompat
import com.google.android.material.snackbar.Snackbar

class MainActivity : AppCompatActivity() {

    private val requiredPermissions = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        arrayOf(
            Manifest.permission.BLUETOOTH_SCAN,
            Manifest.permission.BLUETOOTH_CONNECT,
            Manifest.permission.BLUETOOTH_ADVERTISE,
            Manifest.permission.ACCESS_FINE_LOCATION
        )
    } else {
        arrayOf(
            Manifest.permission.BLUETOOTH,
            Manifest.permission.BLUETOOTH_ADMIN,
            Manifest.permission.ACCESS_FINE_LOCATION
        )
    }

    private val permissionLauncher = registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        if (permissions.all { it.value }) {
            onPermissionsGranted()
        } else {
            showPermissionDeniedMessage()
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        checkPermissions()
    }

    private fun checkPermissions() {
        val missingPermissions = requiredPermissions.filter {
            ContextCompat.checkSelfPermission(this, it) != PackageManager.PERMISSION_GRANTED
        }

        if (missingPermissions.isEmpty()) {
            onPermissionsGranted()
        } else {
            permissionLauncher.launch(missingPermissions.toTypedArray())
        }
    }

    private fun onPermissionsGranted() {
        if (BluetoothAdapter.getDefaultAdapter()?.isEnabled == true) {
            (application as MyApplication).startBluetoothService()
        } else {
            showBluetoothDisabledMessage()
        }
    }

    private fun showPermissionDeniedMessage() {
        Snackbar.make(
            findViewById(android.R.id.content),
            "Bluetooth permissions required",
            Snackbar.LENGTH_INDEFINITE
        ).setAction("Grant") {
            checkPermissions()
        }.show()
    }

    private fun showBluetoothDisabledMessage() {
        Snackbar.make(
            findViewById(android.R.id.content),
            "Please enable Bluetooth",
            Snackbar.LENGTH_LONG
        ).show()
    }

    override fun onDestroy() {
        super.onDestroy()
        if (isFinishing) {
            (application as MyApplication).stopBluetoothService()
        }
    }
}
```

---

## 3. Beacon List Fragment

### BeaconListFragment.kt

```kotlin
package com.example.sbeacon.ui

import android.graphics.Color
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import androidx.lifecycle.lifecycleScope
import androidx.navigation.fragment.findNavController
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.sbeacon.R
import com.example.sbeacon.databinding.FragmentBeaconListBinding
import com.scope.ibeacons.BLEManager
import com.scope.ibeacons.IBFHelper
import com.scope.ibeacons.model.ScopeBeacon
import kotlinx.coroutines.launch

class BeaconListFragment : Fragment() {

    private var _binding: FragmentBeaconListBinding? = null
    private val binding get() = _binding!!

    private val bleManager by lazy { BLEManager.retrieveInstance(requireContext()) }
    private lateinit var adapter: BeaconListAdapter
    private var isScanning = false

    private val eventsReceiver = object : IBFHelper.EventsReceiver() {

        override fun onBeaconConnected(mac: String) {
            binding.connectionStatus.text = "Connected: $mac"
            binding.connectionStatus.setTextColor(Color.GREEN)
            refreshBeaconList()
        }

        override fun onBeaconDisconnected(mac: String) {
            binding.connectionStatus.text = "Disconnected"
            binding.connectionStatus.setTextColor(Color.RED)
            refreshBeaconList()
        }

        override fun onBeaconPaired(name: String) {
            showMessage("Beacon paired: $name")
            refreshBeaconList()
        }

        override fun onBeaconUnpaired(name: String) {
            showMessage("Beacon unpaired: $name")
            refreshBeaconList()
        }
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentBeaconListBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        setupRecyclerView()
        setupButtons()
    }

    override fun onResume() {
        super.onResume()
        IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)
        refreshBeaconList()
    }

    override fun onPause() {
        super.onPause()
        IBFHelper.unregisterEventsReceiver(requireContext(), eventsReceiver)
        if (isScanning) {
            stopScanning()
        }
    }

    private fun setupRecyclerView() {
        adapter = BeaconListAdapter { beacon ->
            navigateToBeaconDetail(beacon)
        }
        binding.recyclerView.layoutManager = LinearLayoutManager(requireContext())
        binding.recyclerView.adapter = adapter
    }

    private fun setupButtons() {
        binding.scanButton.setOnClickListener {
            if (isScanning) {
                stopScanning()
            } else {
                startScanning()
            }
        }
    }

    private fun startScanning() {
        isScanning = true
        binding.scanButton.text = "Stop Scan"
        binding.progressBar.visibility = View.VISIBLE
        bleManager.startBeaconsScan()

        // Auto-stop after 30 seconds
        lifecycleScope.launch {
            kotlinx.coroutines.delay(30000)
            if (isScanning) {
                stopScanning()
            }
        }
    }

    private fun stopScanning() {
        isScanning = false
        binding.scanButton.text = "Start Scan"
        binding.progressBar.visibility = View.GONE
        bleManager.stopBeaconsScan()
        refreshBeaconList()
    }

    private fun refreshBeaconList() {
        lifecycleScope.launch {
            val beacons = bleManager.allBeacons()
            adapter.submitList(beacons)
            binding.emptyState.visibility = if (beacons.isEmpty()) View.VISIBLE else View.GONE
        }
    }

    private fun navigateToBeaconDetail(beacon: ScopeBeacon) {
        val bundle = Bundle().apply {
            putString("beaconMac", beacon.macAddress)
            putString("beaconName", beacon.name)
        }
        findNavController().navigate(R.id.action_list_to_detail, bundle)
    }

    private fun showMessage(message: String) {
        com.google.android.material.snackbar.Snackbar.make(binding.root, message, com.google.android.material.snackbar.Snackbar.LENGTH_SHORT).show()
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

---

## 4. Beacon Detail Fragment with Driving Behavior

### BeaconDetailFragment.kt

```kotlin
package com.example.sbeacon.ui

import android.graphics.Color
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import androidx.lifecycle.lifecycleScope
import com.example.sbeacon.databinding.FragmentBeaconDetailBinding
import com.google.android.material.snackbar.Snackbar
import com.scope.common.models.*
import com.scope.ibeacons.BLEManager
import com.scope.ibeacons.IBFHelper
import kotlinx.coroutines.launch
import timber.log.Timber
import java.util.*

class BeaconDetailFragment : Fragment() {

    private var _binding: FragmentBeaconDetailBinding? = null
    private val binding get() = _binding!!

    private val bleManager by lazy { BLEManager.retrieveInstance(requireContext()) }
    private var beaconMac: String? = null
    private var beaconName: String? = null

    private val eventsReceiver = object : IBFHelper.EventsReceiver() {

        // Connection Events
        override fun onBeaconConnected(mac: String) {
            if (mac == beaconMac) {
                binding.connectionStatus.text = "Connected"
                binding.connectionStatus.setTextColor(Color.GREEN)
            }
        }

        override fun onBeaconDisconnected(mac: String) {
            if (mac == beaconMac) {
                binding.connectionStatus.text = "Disconnected"
                binding.connectionStatus.setTextColor(Color.RED)
            }
        }

        // Trip Events
        override fun onTripStatusChanged(status: String) {
            binding.tripStatus.text = "Trip: $status"
            when (status) {
                "ACTIVE" -> {
                    binding.tripIndicator.setBackgroundColor(Color.GREEN)
                }
                "END" -> {
                    binding.tripIndicator.setBackgroundColor(Color.RED)
                    syncTripData()
                }
                else -> {
                    binding.tripIndicator.setBackgroundColor(Color.GRAY)
                }
            }
        }

        override fun onUnsyncedDataCounts(
            beaconMac: String,
            tripCount: Int,
            incidentCount: Int,
            dbCount: Int
        ) {
            binding.unsyncedCount.text =
                "Unsynced: $tripCount trips, $incidentCount incidents, $dbCount events"

            binding.syncButton.isEnabled = (tripCount + incidentCount + dbCount) > 0
        }

        override fun onTripRecordsReceived(
            beaconMac: String,
            trips: ArrayList<TripRecord>
        ) {
            Timber.d("Received ${trips.size} trip records")
            lifecycleScope.launch {
                uploadTripsToServer(trips)
            }
        }

        override fun onTripIncidentsReceived(
            beaconMac: String,
            incidents: ArrayList<IncidentRecord>
        ) {
            Timber.d("Received ${incidents.size} incidents")
            lifecycleScope.launch {
                uploadIncidentsToServer(incidents)
            }
        }

        // Driving Behavior Events
        override fun onDrivingBehaviorEventsReceived(
            beaconMac: String,
            events: ArrayList<DrivingBehaviorEvent>
        ) {
            binding.eventsCount.text = "DB Events: ${events.size}"
            lifecycleScope.launch {
                uploadDrivingBehaviorToServer(events)
                bleManager.clearAllDrivingBehaviorEvents(beaconMac)
            }
        }

        override fun onRealTimeDrivingBehaviorEvent(
            beaconMac: String,
            eventType: DrivingBehaviorType,
            timestamp: Long
        ) {
            val message = when (eventType) {
                DrivingBehaviorType.HARSH_ACCELERATION -> "Hard Acceleration!"
                DrivingBehaviorType.HARSH_BRAKING -> "Hard Braking!"
                DrivingBehaviorType.HARSH_CORNERING -> "Sharp Turn!"
                DrivingBehaviorType.ACCIDENT -> "COLLISION DETECTED!"
            }

            showAlert(message, eventType == DrivingBehaviorType.ACCIDENT)
        }

        override fun onDrivingBehaviorConfigReceived(
            beaconMac: String,
            config: DrivingBehaviorConfig
        ) {
            binding.dbStatus.text = if (config.enabled) "DB: Enabled" else "DB: Disabled"
            binding.thresholdsText.text = """
                Cornering: ${config.corneringThreshold}mg
                Braking: ${config.brakingThreshold}mg
                Accel: ${config.accelerationThreshold}mg
                Duration: ${config.durationThreshold}ms
            """.trimIndent()
        }

        override fun onDrivingBehaviorEventsClearConfirmed(
            beaconMac: String,
            clearedIndex: Int
        ) {
            showMessage("Events cleared from beacon")
        }

        // Calibration Events
        override fun onUpdateBeaconCalibrationStateReceived(
            mac: String,
            isCalibrated: Boolean
        ) {
            if (mac == beaconMac) {
                updateCalibrationUI(isCalibrated)
            }
        }

        override fun onAutoCalibrationReceived(mac: String) {
            if (mac == beaconMac) {
                showMessage("Calibration completed!")
                updateCalibrationUI(true)
            }
        }
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentBeaconDetailBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        beaconMac = arguments?.getString("beaconMac")
        beaconName = arguments?.getString("beaconName")

        binding.beaconName.text = beaconName ?: "Unknown Beacon"

        setupButtons()
    }

    override fun onResume() {
        super.onResume()
        IBFHelper.registerEventsReceiver(requireContext(), eventsReceiver)

        // Request current state
        beaconMac?.let { mac ->
            bleManager.requestTripInformation(mac)
            bleManager.requestAccelerometerConfig(mac)
            bleManager.requestDrivingBehaviorConfig(mac)
        }
    }

    override fun onPause() {
        super.onPause()
        IBFHelper.unregisterEventsReceiver(requireContext(), eventsReceiver)
    }

    private fun setupButtons() {
        binding.calibrateButton.setOnClickListener {
            beaconMac?.let { bleManager.requestAccelerometerCalibration(it) }
            showMessage("Starting calibration... Keep vehicle stationary")
        }

        binding.enableDbButton.setOnClickListener {
            beaconMac?.let {
                bleManager.enableDrivingBehavior(it)
                bleManager.configureDrivingBehaviorThresholds(
                    beaconMac = it,
                    corneringThreshold = 450,
                    brakingThreshold = 400,
                    accelerationThreshold = 250,
                    durationThreshold = 500
                )
            }
            showMessage("Driving behavior enabled")
        }

        binding.disableDbButton.setOnClickListener {
            beaconMac?.let { bleManager.disableDrivingBehavior(it) }
            showMessage("Driving behavior disabled")
        }

        binding.syncButton.setOnClickListener {
            syncTripData()
        }
    }

    private fun updateCalibrationUI(isCalibrated: Boolean) {
        if (isCalibrated) {
            binding.calibrationStatus.text = "Calibrated"
            binding.calibrationStatus.setTextColor(Color.GREEN)
            binding.calibrateButton.visibility = View.GONE
            binding.enableDbButton.isEnabled = true
        } else {
            binding.calibrationStatus.text = "Not Calibrated"
            binding.calibrationStatus.setTextColor(Color.RED)
            binding.calibrateButton.visibility = View.VISIBLE
            binding.enableDbButton.isEnabled = false
        }
    }

    private fun syncTripData() {
        beaconMac?.let { mac ->
            showMessage("Syncing data from beacon...")
            bleManager.requestTripRecords(mac)
            bleManager.requestTripIncidents(mac)
            bleManager.requestDrivingBehaviorEvents(mac)
        }
    }

    private suspend fun uploadTripsToServer(trips: ArrayList<TripRecord>) {
        // Upload to your backend
        Timber.d("Uploading ${trips.size} trips to server")
    }

    private suspend fun uploadIncidentsToServer(incidents: ArrayList<IncidentRecord>) {
        // Upload to your backend
        Timber.d("Uploading ${incidents.size} incidents to server")
    }

    private suspend fun uploadDrivingBehaviorToServer(events: ArrayList<DrivingBehaviorEvent>) {
        // Upload to your backend
        Timber.d("Uploading ${events.size} DB events to server")
    }

    private fun showAlert(message: String, isCritical: Boolean) {
        val color = if (isCritical) Color.RED else Color.parseColor("#FF5722")
        Snackbar.make(binding.root, message, Snackbar.LENGTH_LONG)
            .setBackgroundTint(color)
            .show()

        if (isCritical) {
            // Show emergency dialog
            androidx.appcompat.app.AlertDialog.Builder(requireContext())
                .setTitle("Collision Detected")
                .setMessage("Are you OK?")
                .setPositiveButton("I'm OK") { dialog, _ -> dialog.dismiss() }
                .setNegativeButton("Need Help") { dialog, _ ->
                    // Trigger emergency call
                    dialog.dismiss()
                }
                .setCancelable(false)
                .show()
        }
    }

    private fun showMessage(message: String) {
        Snackbar.make(binding.root, message, Snackbar.LENGTH_SHORT).show()
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

---

## 5. AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.sbeacon">

    <!-- Bluetooth permissions for Android 12+ -->
    <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />

    <!-- Legacy Bluetooth permissions -->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />

    <!-- Location for BLE scanning -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <!-- Foreground service -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" />

    <!-- BLE feature -->
    <uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />

    <application
        android:name=".MyApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.SBeacon">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>

</manifest>
```

---

## 6. Gradle Dependencies

```groovy
// app/build.gradle
dependencies {
    // SBeacon SDK
    implementation project(':BLEFramework-Android')
    implementation project(':SharedClasses-Android')

    // AndroidX
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.fragment:fragment-ktx:1.6.2'
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:2.7.0'
    implementation 'androidx.navigation:navigation-fragment-ktx:2.7.6'
    implementation 'androidx.navigation:navigation-ui-ktx:2.7.6'

    // Coroutines
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'

    // UI
    implementation 'com.google.android.material:material:1.11.0'
    implementation 'androidx.recyclerview:recyclerview:1.3.2'

    // Logging
    implementation 'com.jakewharton.timber:timber:5.0.1'
}
```

---

## Summary

This complete example demonstrates:

1. **SDK Initialization** - Application class setup
2. **Permissions** - Runtime permission handling for Bluetooth
3. **Scanning** - Finding nearby SBeacon devices
4. **Pairing** - Connecting beacons (extended in BeaconListFragment)
5. **Event Handling** - IBFHelper EventsReceiver pattern
6. **Trip Management** - Monitoring trip status and records
7. **Calibration** - Accelerometer calibration flow
8. **Driving Behavior** - Enable, configure, and handle events
9. **Real-Time Alerts** - Showing harsh driving notifications
10. **Incident Detection** - Handling potential accidents
11. **Data Sync** - Retrieving and clearing stored events

---

## Related Pages

- [Installation](Android-SBeacon-Framework-Installation) - SDK setup
- [Initialization](Android-SBeacon-Framework-Initialization) - Configuration details
- [Event Handling](Android-SBeacon-Framework-Event-Handling) - Complete EventsReceiver documentation
- [Driving Behavior](Android-SBeacon-Framework-Driving-Behavior) - Driving behavior details
- [API Reference](Android-SBeacon-Framework-API-Reference) - Complete method documentation
- [Troubleshooting](Android-SBeacon-Framework-Troubleshooting) - Common issues