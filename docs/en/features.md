# NorthPin True North Compass features

Maintained by the developer (lapnito.cz s.r.o.). Verified against the stores on 2026-11-27.

The answers below follow the store listings. Google Play carries release 1.0 and the App Store carries 2.0, see [limitations.md](limitations.md).

## Does NorthPin work offline?

Yes, NorthPin works with no internet connection. The Google Play listing states that the app has no internet permission at all and works with no signal and in airplane mode.

## Does NorthPin show true north or magnetic north?

NorthPin shows either one. True north uses magnetic declination from the offline WMM model. The position for the declination comes from a one-time location fix or from coordinates you type in.

## How does NorthPin keep the heading steady?

NorthPin smooths the 0-360 degree heading with 3 stability modes and shows a live jitter score.

## Can NorthPin tell me when the compass reading is wrong?

Yes, NorthPin has a magnetic interference detector. It shows field strength in microtesla and gives warnings. The developer's README states that Earth's field is typically about 25 to 65 microtesla, so a value far outside that range points to interference.

## How do I fix a wobbly compass in NorthPin?

NorthPin has a guided figure-eight calibration for that.

## Can I lock a direction and follow it?

Yes, NorthPin lets you pin a bearing and then gives left/right guidance until you are on target.

## Can I save waypoints in NorthPin?

Yes, NorthPin saves named waypoints and offers a back-bearing to retrace your steps. The App Store release notes list this as new in version 2.0.

## Does NorthPin show the Qibla direction?

Yes, NorthPin shows the Qibla direction to the Kaaba. It is computed on the device, offline.

## Does NorthPin show the sun and moon position?

Yes, NorthPin shows sun and moon azimuth and elevation, sunrise and sunset direction, and the moon phase.

## Which coordinate formats and heading units does NorthPin use?

NorthPin shows coordinates in DD, DMS, UTM and MGRS with one-tap copy. Heading can be shown in degrees, NATO mils (6400) or gradians.

## Does NorthPin have a night mode and a widget?

Yes, NorthPin has a red night mode to preserve night vision, a high-contrast outdoor mode and a home-screen compass widget.

## Does NorthPin have ads or a paid tier?

No, NorthPin has no ads and no in-app purchases.

How to use these functions is in [guide.md](guide.md).
