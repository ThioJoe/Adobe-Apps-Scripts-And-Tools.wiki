# ThioUtils.jsx - Function Reference

This is a reference for all available functions in the `ThioUtils.jsx` library. Functions are organized into categories for easier access. For example, to call `getTopTrackItemAtPlayhead`, you can use either the direct `ThioUtils.getTopTrackItemAtPlayhead()` or the categorized `ThioUtils.clips.getTopTrackItemAtPlayhead()`.

I'll try to keep this up to date but create an issue post if you notice any inconsistencies with the latest version of the script.

---

## `clips` - Clip & Track Item Functions
- **`getTopTrackItemAtPlayhead`**: Determines the top track item or its index at the current playhead position.
- **`getFirstAvailableTrackIndex`**: Gets the first available track with no clips at a desired time or range.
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

---

## `effects` - Effect & Component Functions
- **`GetEffectComponent`**: Retrieves a specific effect component from a clip by its display name.
- **`GetEffectComponentArray`**: Retrieves all effect components of a given clip, with an optional name filter.
- **`GetEffectComponentPropertyArray`**: Retrieves all properties from an effect component, or a single property by name.
- **`GetEffectComponentProperty`**: Gets a single property from a component by name.
- **`GetEffectComponentAndProperty`**: Gets a specific property (e.g., 'Scale') from a specific effect (e.g., 'Motion') on a clip.
- **`checkHasEffectComponentInstance`**: Checks if a clip has an effect component with a specific instance name (e.g., "Shape 01").

---

## `transitions` - Transition Functions
- **`addTransitionOnEnds`**: Adds a specified transition to both ends of one or more clips.
- **`getTransitionsForSelectedClips`**: Gathers detailed information about transitions on selected clips.

---

## `edit` - Editing & Manipulation Functions
- **`fillFrameWithClip`**: Sets the scale of clip(s) to fill the sequence frame.
- **`trimClipStart`**: Trims the start of a clip without moving the rest of the clip.
- **`trimClipEnd`**: Trims the end of a clip without moving the rest of the clip.
- **`removeMotionKeyframes`**: Removes all motion keyframes from a clip, optionally setting static values.
- **`getOrUpdateMogrtText`**: Gets or updates a text property for an After Effects-based MoGRT.
- **`rippleDeleteEmptySpaceOnTrack`**: Ripple deletes all empty gaps on a specified track.

---

## `time` - Time & Ticks Functions
- **`ticksToSeconds`**: Converts a tick count to seconds.
- **`ticksToTimeObject`**: Converts a tick count to a Premiere Time object.
- **`secondsToTimeObject`**: Converts seconds to a Premiere Time object.
- **`singleFrameTimeObject`**: Creates a Time object representing a single frame's duration.
- **`convertTimeObjectToNearestFrame`**: Rounds a Time object to the nearest frame based on the sequence timebase.
- **`getTimecodeString_FromTimeObject`**: Converts a Time object to a formatted timecode string.
- **`framesToTicks`**: Converts a number of frames to ticks.
- **`ConvertTimelineTicksToSourceTicks`**: Converts a timeline position in ticks to the corresponding position within a clip's source media.
- **`ConvertTimelineTimetoSourceTime`**: Converts a timeline Time object to the corresponding Time within a clip's source media.
- **`ConvertSourceTimeToTimelineTime`**: Converts a source Time object to the corresponding Time on the timeline for a given clip.
- **`addTime`**: Adds two Time objects together.
- **`subtractTime`**: Subtracts one Time object from another.

---

## `checks` - Conditional Check Functions
- **`checkIfAnyClipsInTimeRangeOnTrack`**: Checks if any clips exist on a specific track within a given time range.
- **`checkIfPlayheadIsInClip`**: Checks if the playhead is within the time range of a given clip or clips.
- **`checkWarnDuration`**: Warns if the active sequence duration exceeds JavaScript's MAX_SAFE_INTEGER.
- **`doesIntArrayAContainIntB`**: Checks if an array of integers contains a specific integer.
- **`doesAContainTrackB`**: Checks if an array of clips contains a specific clip by comparing properties.
- **`isClipASameAsClipB`**: Checks if two clip objects are the same by comparing their properties.

---

## `cog` - Check or Get Functions
- **`checkOrGetActiveSequence`**: Returns a provided sequence, or the active sequence if none is provided.
- **`checkOrGetSelectedClips`**: Returns a provided clip or collection, or the selected clips if none are provided.

---

## `util` - General Utility Functions
- **`convertToArray`**: Converts a collection or a single item into a standard JavaScript array.
- **`getResolutionFromProjectItem`**: Gets the video resolution from a clip's or project item's metadata.
- **`getCurrentScriptDirectory`**: Returns the directory of the currently running script.
- **`joinPath`**: Joins multiple path segments into a single path string.
- **`relativeToFullPath`**: Converts a relative path to a full path based on the current script's location.
- **`startsWith`**: Checks if a string starts with a given prefix. (Defaults to case-insensitive).
- **`containsStr`**: Checks if a string contains a given substring. (Defaults to case-insensitive).
- **`getCallingFile`**: Gets the file name of the original script that initiated a script chain.
- **`pathToFileName`**: Extracts the file name from a full path string.
- **`isNullOrEmptyStr`**: Checks if a variable is null, undefined, or an empty string.
- **`isNullOrUndefined`**: Checks if a variable is null or undefined.
- **`isUndefined`**: Checks if a variable is undefined.
- **`isDefined`**: Checks if a variable is defined (not undefined).

---

## `system` - System-Level Functions
*Note: These functions require the optional `ThioUtils.dll` external library.*
- **`isThioUtilsLibLoaded`**: Checks if the external ThioUtils library is loaded.
- **`playErrorBeep`**: Plays a system error sound.
- **`playSuccessBeep`**: Plays a system success/OK sound.
- **`playSystemSoundID`**: Plays a system sound by its Windows message ID.
- **`playSystemSound`**: Plays a system sound by its alias or filename.
- **`copyToClipboard`**: Copies a given string to the Windows clipboard.