```c
MagicNumber		uint32
VersionNumber		uint32
count of items		int32
for each item:
	type		uint16
	group		uint16
	colour		uint16
	pos.x		float
	pos.y		float
	pos.z		float
	dir.x		float
	dir.y		float
	dir.z		float
	up.x		float
	up.y		float
	up.z		float
	active-delay	float
	in-active-delay	float
	gen-type	uint16
	gen-delay	float
	primary		int16
	secondary	int16
	sfx-filename	int8 - appears to loop forever as long as the value is defined inside of forsaken?
	volume		float
	speed		float
	sfx-type	int16
```