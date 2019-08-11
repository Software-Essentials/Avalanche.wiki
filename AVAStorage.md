## `class AVAStorage`

Can be used to store large or structured files.

When dealing with structured files this class saves data in [`AVARecordZone`](https://github.com/noriacorp/Avalanche/wiki/AVARecordZone)s.

**List of functions:**
* **`getRecordZone()`** - Returns an [`AVARecordZone`](https://github.com/noriacorp/Avalanche/wiki/AVARecordZone) with a specified name.
* **`recordZoneExists()`** - Checks if the `AVAStorage` contains the [`AVARecordZone`](https://github.com/noriacorp/Avalanche/wiki/AVARecordZone) with the specified name.
* **`addRecordZone()`** - Adds a [`AVARecordZone`](https://github.com/noriacorp/Avalanche/wiki/AVARecordZone) to the `AVAStorage`.
* **`deleteRecordZone()`** - Deletes a [`AVARecordZone`](https://github.com/noriacorp/Avalanche/wiki/AVARecordZone) from the `AVAStorage`.
* **`save()`** - Saves the updated [`AVARecordZone`](https://github.com/noriacorp/Avalanche/wiki/AVARecordZone) in the `AVAStorage`.