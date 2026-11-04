This is a reference for all available functions in the `ThioUtils.jsx` library.

Functions are organized into categories for easier access via Intellisense. For example, to call `getTopTrackItemAtPlayhead`, you can use either the direct `ThioUtils.getTopTrackItemAtPlayhead()` or the categorized `ThioUtils.clips.getTopTrackItemAtPlayhead()`.

I'll try to keep this up to date but create an issue post if you notice any inconsistencies with the latest version of the script.

---

## `clips` - Clip & Track Item Functions
- **`getTopTrackItemAtPlayhead`**: Determines the top track item or its index at the current playhead position.
- **`getFirstAvailableTrackIndex`**: Gets the first video track with no clips at the playhead or a given time range, adding a track if none is free.
- **`GetAllVideoClipsUnderPlayhead_AsObjectArray`**: Returns an array of video clips intersecting the current playhead position.
- **`GetSelectedVideoClips`**: Retrieves an array of currently selected video clips from the active sequence.
- **`getSelectedClipInfoQE`**: Gathers detailed information about currently selected clips using the QE DOM.
- **`getSelectedClipInfoVanilla`**: Gathers detailed information about currently selected clips using the vanilla (non-QE) DOM.
- **`getQEClipFromVanillaClip`**: Retrieves the corresponding QE clip object for a given vanilla clip object.
- **`getSortedClipsArray`**: Returns a new array of clips sorted by their start time.
- **`getIntrinsicMediaType`**: Gets the intrinsic media type (e.g., "Still Image") from a clip's project item metadata.
- **`getAllClipsInSequence`**: Gets all video and/or audio clips for a given sequence.
- **`getQEClipsArrayFromVanillaClips`**: Retrieves the corresponding QE clip objects for an array of vanilla clip objects.
- **`getClipInfoQE`**: Gathers detailed information about a specified array of clips using the QE DOM.

---

## `sequences` - Sequence Functions
- **`getAllQESequencesInProject`**: Gets all sequences in the current project as an array of QESequence objects.
- **`getSelectedSequencesArray`**: Gets an array of selected sequences from the Project panel.
- **`getQESequenceFromVanilla`**: Gets the corresponding QESequence object for a given regular Sequence object.
- **`getVanillaSequenceFromQE`**: Gets the corresponding regular Sequence object for a given QESequence object.
- **`getSelectedSequencesQE`**: Gets the selected sequences in the project panel as QESequence objects.
- **`clearSelections`**: Unselects any clips currently selected in a sequence.
- **`getSequenceFromProjectItem`**: Gets the Sequence object corresponding to a Sequence ProjectItem.
- **`getSequenceFromClip`**: Finds the sequence that contains a given clip.
- **`lockAllTracksInSequence`**: Locks all audio and/or video tracks in a sequence, or unlocks them with the `unlock` option.
- **`unlockAllTracksInSequence`**: Unlocks all audio and/or video tracks in a sequence.
- **`setTargetedTracksFromSelectedClips`**: Targets the tracks that contain selected clips and untargets the rest.
- **`getTrackIndexesWithSelectedClips`**: Gets the indexes of the video or audio tracks that contain selected clips.
- **`makeSequenceCopy`**: Duplicates a sequence by its Project panel path, renames it, and optionally moves it to a bin.
- **`getLatestClipEndTimeInSequence`**: Gets the latest clip end time on the given video tracks (all video tracks by default).

---

## `project` - Project Panel Functions
- **`getBinByName`**: Gets a bin by name from the root or from inside another bin.
- **`getBinByPath`**: Gets a bin using a path like `Bin/Sub Bin`.
- **`getItemParentBin`**: Gets the bin that contains a project item.
- **`getItemInBinByName`**: Finds project items by name in a bin, optionally including sub-bins and filtering by item type.
- **`getItemByPath`**: Finds project items using a path like `Bin/Sub Bin/Item Name`.
- **`getProjectItemLabelColorIndex`**: Gets the label color index of a project item.
- **`setProjectItemLabelColor`**: Sets the label color of one or more project items.
- **`getFirstAvailableProjectItemName`**: Gets the first unused project item name, adding an incrementing number if the name is taken.
- **`getProjectFolderPath`**: Gets the path of the folder containing the current .prproj file.
- **`getProjectName`**: Gets the project file name without the .prproj extension.

---

## `effects` - Effect & Component Functions
- **`GetEffectComponent`**: Retrieves a specific effect component from a clip by its display name.
- **`getEffectComponentCollection`**: Gets the effect component collection of a clip or project item, even if it's empty.
- **`GetEffectComponentArray`**: Retrieves all effect components of a clip or project item, with an optional name filter.
- **`GetEffectComponentPropertyArray`**: Retrieves all properties from an effect component, or a single property by name.
- **`GetEffectComponentProperty`**: Gets a single property from a component by name.
- **`GetEffectComponentAndProperty`**: Gets a specific property (e.g., 'Scale') from a specific effect (e.g., 'Motion') on a clip.
- **`checkHasEffectComponentInstance`**: Checks if a clip has an effect component with a specific instance name (e.g., "Shape 01").

---

## `transitions` - Transition Functions
- **`addTransitionOnEnds`**: Adds a specified transition to the start and/or end of one or more clips.
- **`getTransitionsForSelectedClips`**: Gathers detailed information about the transitions on the given clips.
- **`getClipSourceRange_WithTransitions`**: Gets a clip's source range, extended to include footage used by its transitions.
- **`getClipTimelineRange_WithoutTransitions`**: Gets a clip's timeline range with the parts covered by transitions excluded.
- **`getClipTimelineRanges_WithoutTransitions`**: Same as `getClipTimelineRange_WithoutTransitions`, for multiple clips at once.

---

## `edit` - Editing & Manipulation Functions
- **`fillFrameWithClip`**: Sets the scale of clip(s) to fill the sequence frame.
- **`moveClips`**: Moves or copies clips to a new time, either absolute or as a relative shift.
- **`trimClipStart`**: Trims or extends the start of a clip, by an amount or to an absolute time, without moving the rest of the clip.
- **`trimClipEnd`**: Trims or extends the end of a clip, by an amount or to an absolute time, without moving the rest of the clip.
- **`removeMotionKeyframes`**: Removes all motion keyframes from a clip, optionally setting static values.
- **`getOrUpdateMogrtText`**: Gets or updates a text property for an After Effects-based MoGRT.
- **`rippleDeleteEmptySpaceOnTrack`**: Ripple deletes all empty gaps on a specified track.

---

## `time` - Time & Ticks Functions
- **`ticksToSeconds`**: Converts a tick count to seconds.
- **`ticksToTimeObject`**: Converts a tick count to a Premiere Time object.
- **`secondsToTimeObject`**: Converts seconds to a Premiere Time object.
- **`makeTimeObjUniversal`**: Converts a Time object, seconds number, or ticks string to a Time object.
- **`singleFrameTimeObject`**: Creates a Time object representing a single frame's duration.
- **`convertTimeObjectToNearestFrame`**: Rounds a Time object to the nearest frame based on the sequence timebase.
- **`getTimecodeString_FromTimeObject`**: Converts a Time object to a formatted timecode string, using the timebase of a given sequence, clip, or project item.
- **`framesToTicks`**: Converts a number of frames to ticks.
- **`ConvertTimelineTicksToSourceTicks`**: Converts a timeline position in ticks to the corresponding position within a clip's source media.
- **`ConvertTimelineTimetoSourceTime`**: Converts a timeline Time object to the corresponding Time within a clip's source media.
- **`ConvertSourceTimeToTimelineTime`**: Converts a source Time object to the corresponding Time on the timeline for a given clip.
- **`addTime`**: Adds two Time objects together.
- **`subtractTime`**: Subtracts one Time object from another.
- **`getFrameRateObj_FromSequence`**: Gets a FrameRate object for a sequence, for use with TickTime.
- **`timecodeStringToTimeObj`**: Converts a timecode string to a Time object using a sequence's frame rate and display format.

---

## `markers` - Marker Functions
- **`getMarkerColorString_fromNumber`**: Gets a marker color name from its color index.
- **`getMarkerColorString`**: Gets the color name of a marker.
- **`getPredominantMarker_ForTimeRange`**: Gets the marker that covers the most of a given time range.
- **`getMarkersAtTime`**: Gets all markers at a given time (the playhead by default).

---

## `checks` - Conditional Check Functions
- **`checkIfAnyClipsInTimeRangeOnTrack`**: Returns the clips within a time range on a track (optionally that track and the ones above it), or false if there are none.
- **`checkIfPlayheadIsInClip`**: Checks if the playhead is within the time range of a given clip or clips.
- **`checkWarnDuration`**: Warns if the active sequence duration exceeds JavaScript's MAX_SAFE_INTEGER.
- **`doesIntArrayAContainIntB`**: Checks if an array of integers contains a specific integer.
- **`doesAContainTrackB`**: Checks if an array of clips contains a specific clip by comparing properties.
- **`isClipASameAsClipB`**: Checks if two clip objects are the same by comparing their properties.
- **`checkIfClipsShareTimeRange`**: Checks whether two clips on different tracks overlap in time, optionally excluding the parts covered by transitions.

---

## `cog` - Check or Get Functions
- **`checkOrGetActiveSequence`**: Returns a provided sequence, or the active sequence if none is provided.
- **`checkOrGetSelectedClips`**: Returns a provided clip or collection, or the selected clips if none are provided.
- **`checkOrGetCurrentTime`**: Converts a provided time to a Time object, or returns the playhead position if none is provided.
- **`checkOrGetSelectedProjectItem`**: Returns the provided project item(s), or the items selected in the Project panel if none are provided.

---

## `util` - General Utility Functions
- **`convertToArray`**: Converts a collection or a single item into a standard JavaScript array.
- **`getResolutionFromProjectItem`**: Gets the video resolution from a clip's or project item's metadata.
- **`getCurrentScriptDirectory`**: Returns the directory of the currently running script.
- **`joinPath`**: Joins multiple path segments into a single path string.
- **`relativeToFullPath`**: Converts a relative path to a full path based on the current script's location.
- **`getFirstAvailableFileNamePath`**: Gets the first unused file path in a folder, adding an incrementing number if the name is taken.
- **`getFileNameStemAndExtension`**: Splits a File's name into its stem and extension.
- **`startsWith`**: Checks if a string starts with a given prefix. (Defaults to case-insensitive).
- **`containsStr`**: Checks if a string contains a given substring. (Defaults to case-insensitive).
- **`getCallingFile`**: Gets the file name of the original script that initiated a script chain.
- **`pathToFileName`**: Extracts the file name from a full path string.
- **`isNullOrEmptyStr`**: Checks if a variable is null, undefined, or an empty string.
- **`isNullOrUndefined`**: Checks if a variable is null or undefined.
- **`isUndefined`**: Checks if a variable is undefined.
- **`isDefined`**: Checks if a variable is defined (not undefined).
- **`logEvent`**: Writes a message to Premiere's Events panel, which also shows a pop-up notification.

---

## `system` - System-Level Functions
*Note: These functions require the optional `ThioUtils.dll` external library.*
- **`isThioUtilsLibLoaded`**: Checks if the external ThioUtils library is loaded.
- **`unloadThioUtilsLib`**: Unloads the external ThioUtils library.
- **`playErrorBeep`**: Plays a system error sound.
- **`playSuccessBeep`**: Plays a system success/OK sound.
- **`playSystemSoundID`**: Plays a system sound by its Windows message ID.
- **`playSystemSound`**: Plays a system sound by its alias or filename.
- **`copyToClipboard`**: Copies a given string to the Windows clipboard.
- **`getClipboardText`**: Gets the text currently on the Windows clipboard.

---

## Uncategorized - Direct Access Only
These aren't in a category, so call them directly, e.g. `ThioUtils.AutoSpeedScaleExpand()`.
- **`GetPlayheadPosition_WithinTimeline_AsTicks`**: Gets the playhead position on the timeline in ticks.
- **`GetPlayheadPosition_WithinSource_AsTicks`**: Gets the playhead position within a clip's source media in ticks, using the selected clip if none is given.
- **`AutoSpeedScaleExpand`**: Sets up a Ken Burns-style zoom with start and end Scale keyframes, at a speed independent of the clip's resolution.
- **`isScriptCalledFromAnotherScript`**: Checks if the current script was called from another script.
- **`testUtilsAlert`**: Shows an alert to confirm ThioUtils.jsx is loaded.
- **`MAX_SAFE_INTEGER`**: Constant for JavaScript's maximum safe integer (2^53 - 1), which older ExtendScript doesn't define.

---

## `shims` - ES5 Shim References
Access these as either `ThioUtils.JSON` or `ThioUtils.shims.JSON`.
- **`JSON`**: Private copy of the es5-shim JSON, unaffected if another script replaces the global JSON.
- **`Array`, `String`, `Object`, `Date`, `Function`, `Number`, `Boolean`**: References to the built-in constructors, including the methods es5-shim adds.