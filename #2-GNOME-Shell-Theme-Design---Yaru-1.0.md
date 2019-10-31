## Disclaimer: this refers to the first iteration of Yaru - The second iteration of Yaru is based on the upstream shell theme and our contrutions to bring both - the upstream shell theme and the yaru 1.0 shell theme - closer together. Reasoning and details can be found here: [One Theme](https://drive.google.com/open?id=1NqUnB0D23vwv5TjKWgS1VU_vUkIoDGfbSzNh_8tlVOI)

______________

# Yaru 1.0

We continued to present the GNOME Shell in it's darkly, subtle and originally form made by the upstream designers who did a really great job. Yet we adapted the colors and assets to the ubuntu colors and design ideads from unity8 and unity7 and of course included some of the design ideas of [Mads Rosendahl](https://github.com/madsrh) and [Stephan Krenn](https://github.com/luxamman).
Thus we also added a good portion of transparency in all kind of places. The main background color we use for the shell is one of the main ubuntu colors called Jet:

![Jet](https://i.imgur.com/jVay2db.png)

The general design idea we tried to bring to life, is that the shell we colored and styled should symbolize an overlay which drops down one level upon your applications. It could be a metaphor to a curtain made of black silk under which the currently running applications hide.

The accent colors we use are

- the new Ubuntu orange

![Orange](https://i.imgur.com/eBeT7hv.png)

- a special green which is only used as a success or notification color

![Green](https://i.imgur.com/yZ3Je7S.png)

- a special light blue in which progresses are colored

![blue](https://i.imgur.com/Ou85ool.png)

## Dock & Panel

Upstream GNOME shell has a medium transparency applied to its panel. We kept this transparency but also added the same level of transparency to the ubuntu dock (dash-to-dock-extension).
When a window is maximized or attached to a screen edge, the dock and panel lose all their transparency and enter a fully opaque "Jet"-color mode.

- Not maximized

![Dock & Panel](https://i.imgur.com/qF6aktj.png)

- Maximized Window

![Maxed](https://i.imgur.com/EXelRse.png)

### Notification badges, active application and running windows indication

The ubuntu dock displays unread notifications (and its count) on the corresponding app icon with a overlaying badge. We colored this badge in the ubuntu success color. We also added a slight border and a subtle drop shadow to differentiate the two layers from each other (badge and icon).
Each Ubuntu-orange dot symbolizes the amount of opened windows of this application. The transparent white background indicates the currently active (foreground) application:

![Notification Badges](https://i.imgur.com/ywLNdg7.png)

## Dash

GNOME has an awesome way of zooming out of the application you use and enter an overview mode called GNOME dash which consists of three basic sub-states.

### Activities

This is an overview which shows all opened applications in the current workspace as thumbnails, but you can also type right away to enter the search result state. Panel and dock keep their transparency but a dark gradient is added upon the whole screen. When you hover above one of the window thumbnails, a medium sized border, colored in a transparent, milky grey, and an ubuntu-orange colored close button appears, with which you can (obviously) close the application:

![Dash1](https://i.imgur.com/hcCZrGd.png)

![close](https://i.imgur.com/j4xmDIN.gif)

When one hovers to the right edge of the screen the workspace panel fades in which also uses the same "Jet"-color as the panel, the dock and the search entry and also the same level of transparency:

![Dash2](https://i.imgur.com/GDPpsyx.png)

You can position one of the window thumbnails of the overview onto the workspace panel "via drag an drop". We didn't change anything here, since this is a functionality and out of our mission:

![Dash3](https://i.imgur.com/c8dYut3.gif)

### Search results

In any possible state of the dash you can just type to start a search. The search result is being displayed in this view. We did not change much here, despite our colors and the addition of the panel&dock transparency to the search entry:

![search](https://i.imgur.com/vk8rUIl.png)

### App Grid

When you press the Ubuntu button or the keyboard shortcut super**+**A a grid of installed-application-icons appears. This has two stacks: "Frequent" and "All" which can be switched to with clicking the buttons in the bottom. What we've changed here, is the running application indicator. We changed this from a 3px underline to an even round Ubuntu-orange dot which is on par with the open window indicator in the dock:

![App Grid](https://i.imgur.com/LkrVIY1.png)

## Popups

We styled the shell popups in the same color (Jet) as the maximized panel & dock. Due to technical constraints it wasn't possible for us to use blur, but we've added a slight (0.025) transparency to apply a bit fresh air into the GNOME shell.  This look is also a little tribute to the look of Unity7. At the edges and in between elements we colored the border in a transparent, light grey to give the very dark popups a better contrast on dark backgrounds:

![Popups](https://i.imgur.com/l5jIvfo.png)

### Message tray & Calendar

After clicking the current date in the middle of the top panel, a calendar and message tray pops up. This pop-up brings some more functionality as it also includes a calendar. We reduced the initial orange here a bit, by working with an orange border rather than an orange full "squircle". The hover effect follow the global hover effect which is a medium gray.

![Message Tray](https://i.imgur.com/1c2d5UN.gif)

### Popup-Sub-Menus

This was (surprisingly) a rather hot topic! In the end we've gone with this version. After clicking one of the elements with a > arrow indicator a sub-menu is being displayed inside the pop-up. It is colored in a slightly lighter, yet still transparent, jet. Popups have no shadow, which is a tradeoff we had to do to keep the boxpointers (little arrow).

![submenus](https://i.imgur.com/uTDd1Tu.gif)

## Application, Video input & workspace switchers

These three overlays can be toggled by certain keyboard shortcuts. We themed all like the shell pop-ups: Jet-colored, a super soft transparency, and with the transparent light grey border. The currently selected element is highlighted with the global light grey. For a better visibility on different backgrounds we've also added a box-shadow.

- App Switcher (Alt + tab)

![App Switcher](https://i.imgur.com/fdBbbiL.gif)

- Workspace Switcher (ctrl+alt+arrow-up/down)

![Workspace switcher](https://i.imgur.com/lhPpB7C.gif)

- Video Input switcher (super+P)

![Videoinputswitcher](https://i.imgur.com/xaqK7f4.gif)

## OSDs

On screen displays pop-up for certain keyboard shortcuts, too. These OSDs are styled as the panel pop-ups and the switcher pop-ups. We tried to color these white but ended up with the dark version, because the contrast is better on most (not all) applications. All progress bars are covered in the globally defined, light blue we use for progress and activities. The box-shadow of the switchers pop-ups is also applied here, for the same reason:

![OSDs](https://i.imgur.com/8ibzoQg.gif)

## Dialogues

Dialogues have the advantage of receiving the dark, radial gradient that is also being applied to the dash. Thus, they have a great contrast when they are either colored light or dark. We've chosen the light version since the most common dialogue - the logout dialogue - receives a fresh and friendly look. 

![Dialogs](https://i.imgur.com/57cHY1v.png)

![Sound Switcher](https://i.imgur.com/urxZ11d.gif)

## Notifications

Since we have a dark top panel in the shell and a dark headerbar in the window, dark notifications had a very bad contrast in these circumstances. So we styled the notifications in the same light and fresh look as we've styled the dialogues.

Transparency added a modern look, but made the notifications cluttered and less eye grabbing, so used a solid white as background. Once blur is available, we will revisit this design.



![USB](https://i.imgur.com/9W4umBJ.jpg)


![Notifications](https://i.imgur.com/d2851YB.png)