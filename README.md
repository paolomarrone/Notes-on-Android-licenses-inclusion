# Notes on Android licenses inclusion

A quick method for extracting Android OSS licenses to custom display, instead of using the [default activity from Google's library](https://developers.google.com/android/reference/com/google/android/gms/oss/licenses/package-summary).

## Extraction

Use the [OSS Licenses Gradle Plugin](https://github.com/google/play-services-plugins/tree/main/oss-licenses-plugin) to gather the license data.

1.  **Add the OSS-licenses-plugin** to your Android project.
	*   **Important:** You must use version **`0.10.9`**. Version `0.10.10` (and potentially newer versions) does not work.
	*   Check your root `build.gradle` (or `libs.versions.toml`) to ensure the version is pinned to `0.10.9`.

2.  **Build a release APK**. The plugin only generates license files during a release build.
	```bash
	./gradlew assembleRelease
	```

3.  **Extract the files** from your APK.
	```bash
	unzip -p path/to/your/app-release.apk raw/third_party_licenses > licenses.txt
	unzip -p path/to/your/app-release.apk raw/third_party_license_metadata > metadata.txt
	```

This produces two files:
*   `licenses.txt`: A single file containing all license text concatenated together.
*   `metadata.txt`: A file where each line maps a library to its license text in `licenses.txt` using the format: `start_byte:length package_name`.

## Parsing

The following JavaScript code shows how to fetch and parse these files, returning a promise that resolves to an array of license objects.

```javascript
function parseLicenses(licensesBuffer, metadataText) {
	const decoder = new TextDecoder('utf-8');
	const metadataLines = metadataText.trim().split('\n');
	const licenses = [];

	for (const line of metadataLines) {
		// Format: start_byte:length package_name
		const match = line.trim().match(/^(\d+):(\d+)\s+(.*)$/);
		if (!match) continue;

		const [, startStr, lenStr, packageName] = match;
		const start = Number(startStr);
		const len = Number(lenStr);

		const licenseSlice = licensesBuffer.slice(start, start + len);
		const license = decoder.decode(licenseSlice);

		licenses.push({ packageName, license });
	}

	return licenses;
}

async function fetchAndParseLicenses(licensesUrl, metadataUrl) {
	try {
		const licenseFilePromise = fetch(licensesUrl).then(res => {
			if (!res.ok) throw new Error(`Failed to load ${licensesUrl}`);
			return res.arrayBuffer(); // Fetch as ArrayBuffer for byte slicing
		});

		const metadataFilePromise = fetch(metadataUrl).then(res => {
			if (!res.ok) throw new Error(`Failed to load ${metadataUrl}`);
			return res.text(); // Fetch as text
		});

		const [licensesBuffer, metadataText] = await Promise.all([
			licenseFilePromise,
			metadataFilePromise
		]);

		const licenses = parseLicenses(licensesBuffer, metadataText);

		// Do something with them
		console.log(licenses);

	} catch (error) {
		console.error("Failed to process licenses:", error);
	}
}

// fetchAndParseLicenses('path/to/licenses.txt', 'path/to/metadata.txt');

```
or use node alternatively

```javascript
import { readFileSync } from 'fs';

function readAndParseLicensesSync(licensesPath, metadataPath) {
	const licensesBuffer = readFileSync(licensesPath); // Returns a Buffer by default
	const metadataText = readFileSync(metadataPath, 'utf8'); // Returns a string
	const licenses = parseLicenses(licensesBuffer, metadataText);
	return licenses;
}
```

Otherwise you can parse and use the licenses in the language and the way you like most.
