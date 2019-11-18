## `class AFStorage`

Can be used to store large or structured files.

When dealing with structured files this class saves data in [`AFRecordZone`](https://github.com/noriacorp/Avalanche/wiki/AFRecordZone)s.

**List of functions:**
* **`getRecordZone()`** - Returns an [`AFRecordZone`](https://github.com/noriacorp/Avalanche/wiki/AFRecordZone) with a specified name.
* **`recordZoneExists()`** - Checks if the `AFStorage` contains the [`AFRecordZone`](https://github.com/noriacorp/Avalanche/wiki/AFRecordZone) with the specified name.
* **`addRecordZone()`** - Adds a [`AFRecordZone`](https://github.com/noriacorp/Avalanche/wiki/AFRecordZone) to the `AFStorage`.
* **`deleteRecordZone()`** - Deletes a [`AFRecordZone`](https://github.com/noriacorp/Avalanche/wiki/AFRecordZone) from the `AFStorage`.
* **`save()`** - Saves the updated [`AFRecordZone`](https://github.com/noriacorp/Avalanche/wiki/AFRecordZone) in the `AFStorage`.