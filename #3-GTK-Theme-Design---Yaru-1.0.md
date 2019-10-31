## Disclaimer: this refers to the first iteration of Yaru - The second iteration of Yaru is based on the upstream gtk theme Adwaita and our contributions to bring both themes, Yaru 1.0 and adwaita, closer together. Reasoning and details can be found here: [One Theme](https://drive.google.com/open?id=1NqUnB0D23vwv5TjKWgS1VU_vUkIoDGfbSzNh_8tlVOI)

____________

# GTK-3-Theme

The "Communitheme" is based on Adwaita-Theme code. We set ourselves the priority to keep our code as close to Adwaita's code as possible.
One of the first pretty set ideas from the discussions on the hub where to use a similar mix of dark and light as the ambiance theme uses. Concrete: a dark header bar upon a light window. 

The GTK-3-Theme is available in two color variants:

- **Light:**
![widgetfactorylight](https://i.imgur.com/ZG7GIYM.png)
- **Dark:**
![widgetfactorydark](https://i.imgur.com/Lw3uxIt.png)

## Headerbars
For both the light and dark theme, we use the same dark headerbar (or title bar for applications that have not yet switched to the new GTK style). We looked at Unity 8 for inspiration, but found the contrast against the light window content, too harsh and cold.
We landed on #292929, but by adding +2 red to the RGB, the color felt warmer, browner and more like Ubuntu.

![hex292929](https://i.imgur.com/u1UfBYe.png)

To make it easier to distinguish overlapping windows, we added a light gray border to the top of the window. This gives the illusion that there's light from above.
The window controls also went through several iterations. Here we kept the orange circle as a link to the Ambiance theme. 
Unfocused windows (backdrop window state) slightly lose their colors to be less attention grabbing.

![headerbarsgif](https://i.imgur.com/ayPBBkd.gif)




## Menus

The first focus when styling the menus was to improve their visibility, so we added the same drop shadow (using a box-shadow CSS property) that we have adopted for Gtk3Popovers. With this drop-shadow, the visibility of the menus stays constantly at the same level - no matter upon which background they are rendered. 
After logical consistency adaptations, like the border-radius of the four background edges, a very hot topic arose: the menu entries. The first version, based on half-rounded edges for the first and the last menu-entry, failed due to technical limitations: a "bleeding" of the hover effect and the complexity of children in the menu hierarchy. We solved this issue adopting a top and bottom padding, so that no menu entry has rounded edges. 

![Menus](https://i.imgur.com/gHcRQ2w.gif)

### Sub-Menus

Submenu items adopt the same style as menus.

![Sub-Menus](https://i.imgur.com/7L6Gds4.gif)

### Top Menus
To make the topmenus more elegant we wanted to melt it together with the headerbar by using the same background color.
Labels for menu entries (_like_ **File, Edit, View**...) are colored gray until selected. On selection the text turns white and we kept the line underneath the label from Adwaita (of course we used orange here).
Similar to the other menus, the menu itself _(the white part)_ have a drop shadow and rounded corners at the bottom. We kept the top corners sharp to avoid that the menu would look detached from the topmenu.

![Topmenus](https://i.imgur.com/5dRtSiP.gif)

## GtkButton

[Skeuomorphism](https://en.wikipedia.org/wiki/Skeuomorph) (i.e. three dimensional look) or flat: that was one of the most discussed topics when styling the buttons and there were several iterations. From gray 3D buttons to white flat buttons. Yet we found a middle ground with a re-engineering of the Unity8 buttons, so they are composed on surfaces on slightly different levels. They start of as just a little bit leveled above the background. The shadows and highlights help users understand which elements are interactive.

![Normal Buttons](https://i.imgur.com/rMsJeF1.png?1)

### Hover
When hovering above the buttons they receive a little more shadow and thus the 3D-look strengthens a bit more

![Normal hover](https://i.imgur.com/aZoJX7Q.gif)

### Active
Active or pressed effect looks like the button surface goes below the main view level, so that it is clearly different than Normal, Hover or disable state.

![Normal active](https://i.imgur.com/g3Xp4lV.gif)

Button style is shared among with the other widget with the similar functionalities, like **ToggleButtons** and **SpinButtons**.


## GtkToggleButton
Toggle buttons are buttons that can keep the pressed state. Their look is the same as normal buttons, except they require one more hover effect when the button is active/pressed (Active Hover).

![normal toggle](https://i.imgur.com/6C6qSVu.png)

### Hover
![Toggle hover](https://i.imgur.com/4iek6lX.gif)

### Active
![Toggle Active](https://i.imgur.com/NVBKWSz.png)

### Active hover
![Toggle active hover](https://i.imgur.com/hZdB3Pb.gif)

## GtkSpinButton

![Spinbutton](https://i.imgur.com/zCO6KGb.png)
![spinbutton horizontal](https://i.imgur.com/ng7RbXL.png)

### Hover
![Spinbtnhover](https://i.imgur.com/jcPPGFQ.gif)

### Active
![Spinbtn active](https://i.imgur.com/MqCA2nY.gif)

## GtkEntry
The entry fields have very subtle top shadow and to give it a sunken look, similar to active toggle buttons.

![Entry](https://i.imgur.com/Ea2RKKt.png)

### Hover
Since entries do not have an active effect, like button, we decided to not provide an hover effect.

![Entry hover](https://i.imgur.com/Y5aFbE8.gif)

### Selected
Entries are active when the user can write on them once selected. As well as other widgets, the selection state is shown by the orange "selection ring".

![Entry active](https://i.imgur.com/IrvFaWh.gif)

## GtkRadioButton
Adopting Unity8 style, we kept the green color for checked elements and same hover effect of both checked and unchecked.

![radiobtn](https://i.imgur.com/3MqlPjn.png)

### Hover
![Radio hover](https://i.imgur.com/36nvt5r.gif)

## GtkCheckButton
![Checkbtn](https://i.imgur.com/ADv5dZH.png)

### Hover
![chkbtnhover](https://i.imgur.com/jymPTbX.gif)

### Active
![chkbtnactive](https://i.imgur.com/B5ebkmR.gif)

## GtkRadioButton with Image
Radio Buttons with image are an exception. They look like buttons, so we used the same button style.

![Radioimg](https://i.imgur.com/2mp8I1A.png)

### Hover
![radioimghover](https://i.imgur.com/KBi5LiL.gif)

### Active
![radioimgactive](https://i.imgur.com/5I3qPrc.gif)

## GtkSpinner

The animated spinning is colored blue to match the theme. The assets come from the Suru icon theme, which is an evolution of Unity8 spinner. 

![Spinner](https://i.imgur.com/1ZmfQdZ.gif)

## GtkSwitch
Again very much inspired by the Unity 8 design, but with the same level effect that button have: the area on which the knob slides is slightly below the main view. Colors are used to indicate active or de-active switch state.

### Hover
![Switchhover](https://i.imgur.com/giV21uT.gif)

### Active
![switchactive](https://i.imgur.com/ANyydz6.gif)

## GtkScale
The scales were also inspired by Unity 8. A thin line, colored blue and gray with a white knob.
As opposed to Unity 8, we had to use circles for the knob, because Gnome Shell does not support squricles. Although this limitation only applies to the shell, we wanted the same style in both GTK and the shell.

![Scale](https://i.imgur.com/oWoc2Zl.png)

### Active
We decided that the selection ring _(or focus ring)_ should span the whole widget, rather than just the knob. 

![Scaleactive](https://i.imgur.com/Ztp9ZiT.gif)
![Scaleprogress](https://i.imgur.com/ysfoIeE.gif)

## GtkNotebook
We kept the classic tab look that also was used in the Ambiance theme, as opposed to the modern trending flat style used in Unity 8, Adwaita and Google's Material design.

![notebook](https://i.imgur.com/WPGekGv.gif)

## GtkTreeView
![treeview](https://i.imgur.com/L1HtLgP.gif)

## GtkTextView
This was yet another hot topic! 
We wanted to move away from the semi transparent orange that was used in Ambiance, because it appeared pink or salmon. We tried the new Ubuntu orange which we also use for selections, but felt that it was too much. The challenge here was that this should be used for text-selections as well as entry fields. We landed on a light version of the blue that we already used for sliders and progress-bars - similar to Unity 8. One of the advantages of using a very light color is that the text color doesn't change when selected.
For the dark theme, we translated this to a slight darker blue with dark text.

![Textview](https://i.imgur.com/hA47cUN.gif)

## GtkIconView
![Iconview](https://i.imgur.com/nHE44Au.gif)

## GtkToolbar


## GtkListBox
This required a lot of experimentation too. We tried a lot of different ideas to reduce the use of orange. Although there were some great ideas, none of them had that Ubuntu feeling. So after the long journey it felt like coming home when we finally returned to the solid orange.
Here we again use gray for hover and change the label to orange with white text and icon on selection.

![listbox](https://i.imgur.com/o6XGozR.gif)

## Undershoots and overshoots
These indicate whether there is content that can be scrolled to. We use a transparent inset shadows instead of the dashed lines that you see in Adwaita.

![Undershoots](https://i.imgur.com/Xahwx7a.png)

## App Notifications
![Notifications](https://i.imgur.com/47XYwJ6.png)

## GtkPopover
Similar to context menus, popovers have a white background, rounded corners and a drop shadow.

![Popover](https://i.imgur.com/oupXnte.gif)

## Infobars
![inforbar1](https://i.imgur.com/rvkxreo.gif)
![Infobar2](https://i.imgur.com/naqH1BR.gif)

## Update notification badges
Notification badges are colored green. This seems like a natural fit as updating is always recommended and the badge is connected to the suggested action button.

![updates](https://i.imgur.com/npilp8Q.png)

# Gtk-2-Theme