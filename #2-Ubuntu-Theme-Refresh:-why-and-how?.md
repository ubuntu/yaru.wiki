# Why?

## Back to GNOME

Unlike Ubuntu's default applications - which stayed gtk based throughout the years - its desktop environment changed from the upstream gnome desktop environment to the canonical made unity desktop environment. 
Yet since 17.10 Ubuntu is [back at GNOME](https://blog.ubuntu.com/2017/04/05/growing-ubuntu-for-cloud-and-iot-rather-than-phone-and-convergence) and with this change the decision was made to stay as close to the upstream GNOME DE as possible.

This decision was followed closely with the exception to include a customized dash-to-dock-gnome-extension, to utilize the popular features of the Ubuntu dock from unity7 and the user desire to include the popular black and orange color combination in form of the ambiance theme. The branding theme Ubuntu grown popular with.

## Ambiance

Since eight years Ubuntu uses the ambiance theme:

Ubuntu 10.04 with the ambiance gtk theme and the humanity icon theme:
![Ambiance1004](https://upload.wikimedia.org/wikipedia/commons/3/35/Ubuntu_10.04_LTS.png)
Ubuntu 18.04 with the ambiance gtk theme and the humanity icon theme:
![Ambiance1804](https://news-cdn.softpedia.com/images/news2/ubuntu-18-04-lts-bionic-beaver-final-beta-released-available-for-download-now-520571-6.jpg)

Although the underlying gtk changed a lot, ambiance and the icon theme adapted to that. 
With

[the base dark color](http://www.color-hex.com/color/3c3b37) as a window title bar background color:

![Base](https://i.imgur.com/1wZOBu9.png)

[a base light color](http://www.color-hex.com/color/f2f1f0) for window backgrounds:

![Ambiancelight](https://i.imgur.com/uqMfwZI.png)

and the classic ubuntu [orange](http://www.color-hex.com/color/f07746) we know from ambiance as an accent color:

![Ambianceorange](https://i.imgur.com/EuDHLqN.png)

## The wish for something new

![Ambiance](https://i.imgur.com/q8VXs0M.png)

Though the ambiance gtk theme brought the "Ubuntu feel" to the GNOME shell and the design ideas still work, in terms of usability, most of it's design metaphors started to look a bit antiquated.
- The header bar uses a gradient

![Headerbar](https://i.imgur.com/GUyEcmX.png)

- the buttons use a gradient and a very deep press effect

![ambiancebuttons](https://i.imgur.com/ndQb4yS.png)

- the colors look rather soft or "washed out"
- there are not many colors and orange is used for many things including selection of elements, text, radio buttons and checkboxes

Most popular user interfaces followed the general trend to utilize a rather flat surface and soft effects for buttons or other control elements, including [Unity8](https://www.youtube.com/watch?time_continue=120&v=QZ05o0RPwUQ).

# The call

During the Artful development cycle (17.10) Didier Roche was [blogging about the Fit and Finish sprint](https://didrocks.fr/2017/08/25/ubuntu-gnome-shell-in-artful-day-8/) where people who were experienced with CCS/themeing were invited to help out with the transistion [back to Gnome](https://blog.ubuntu.com/2017/04/05/growing-ubuntu-for-cloud-and-iot-rather-than-phone-and-convergence). The goal was to fix inconsistencies, performance, behavioural or visual issues, but a general wish in the community arose to bring a fresh, modern and sharp look to Ubuntu. This was probably because the community followed the long developed but sadly discontinued creation of Unity8 and it's very popular design ideas.

![comment](https://i.imgur.com/0aEPMoD.jpg)

Thus a [call](https://community.ubuntu.com/t/call-for-participation-an-ubuntu-default-theme-lead-by-the-community) was made - to participate in the creation of the new default GTK3&GNOME Shell Theme for Ubuntu.

# How?

Starting in [design discussions](https://community.ubuntu.com/t/mockups-new-design-discussions/1898) and [design mock-up threads](https://community.ubuntu.com/t/design-mockups-updates-designer-only/2053/) on the community hub, one of the more or less set portions of extracted design were
- use and improve the [Suru Icon Theme](https://dribbble.com/shots/2445623-Suru-App-Icons) with the [Freedesktop compatible Suru Icon Theme](https://snwh.org/suru) as a starting point:
![image](https://user-images.githubusercontent.com/15329494/72533896-d7b86c80-386d-11ea-9515-9e48195b1212.png)
![image](https://user-images.githubusercontent.com/15329494/72534418-ac824d00-386e-11ea-90d1-1ae4f1ef94dd.png) 

- orientate at Unity8 were it makes sense and fits into GNOME
- Use the [color palette](http://colorpeek.com/#FFF,F7F7F7,E5E5E5,5d5d5d,CDCDCD,666,111,000,333,C7162B,F99B11,0E8420,335280,007AA6) from the [vanilla framework made by canonical](https://docs.vanillaframework.io/settings/color-settings) and the [colors](http://colorpeek.com/#E95420,77216F,5E2750,2C001E,AEA79F) from [the Ubuntu brand](https://design.ubuntu.com/brand/colour-palette/) as a starting point

## Why not just take the pure gnome upstream themes?

While upstream is clearly doing a marvelous job with design, not everything fits exactly to the visual design language of Ubuntu and Canonical.
After several iterations of modifying the upstream themes quiet heavily, we've ended with a less invasive approach which is described on [this](https://github.com/ubuntu/yaru/wiki/%233-Yaru-theme-suite-workflow-and-guidelines) wiki page.

