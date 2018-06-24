# The Start
Starting in [design discussions](https://community.ubuntu.com/t/mockups-new-design-discussions/1898) and [design mock-up threads](https://community.ubuntu.com/t/design-mockups-updates-designer-only/2053/) on the community hub, one of the more or less set portions of extracted design were
- the [color palette](http://colorpeek.com/#f7f7f7,cdcdcd,888888,666666,5d5d5d,3b3b3b,111111,e95420,762572,ed3146,3eb34f,19b6ee) from 
 unity8 and/or ubuntu touch:

![Colors](https://user-images.githubusercontent.com/15329494/39931491-db78c370-553d-11e8-81a1-c5a85d29e32b.jpg)

![colors](https://i.imgur.com/g9kx6zj.png)

- the [design concept by @luxamman](http://stefaneduardkrenn.com/finding-ubuntu/)


# Gtk-3-Theme

![widgetfactorylight](https://i.imgur.com/h1nKYKi.png)

![widgetfactorydark](https://i.imgur.com/jbzRIVz.png)

## Menus

The first focus when styling the menus was to receive a proper usability. So we added the same drop shadow, also known as box-shadow in the context of gtk3-theming, as we've added to the Gtk3Popovers. With this drop-shadow the visibility of the menus stays constantly at the same level - no matter upon which background they are rendered. 
After logical consistency adaptions, like the border-radius of the four background edges, a very hot topic arose: the menu entries. Our first beautiful atempt to have no background padding at all but using half-rounded edges for the first and the last menu-entry, failed due to technical limitations: a "bleeding" of the hover effect. and the complexity of childs in the menu hierarchy. Finally we've gone with the convenience and adapted the shape and the entries of our menu to commonly known solutions from popular software availible. 

![Menus](https://i.imgur.com/gHcRQ2w.gif)

### Sub-Menus
![Sub-Menus](https://i.imgur.com/7L6Gds4.gif)

### Top Menus
![Topmenus](https://i.imgur.com/5dRtSiP.gif)

## GtkButton

Skeuomorphism (i.e. three dimensional look) or flat: that was one of the most discussed topics when styling the buttons. There were several atemps. From grey 3D buttons to white flat buttons. Yet we found a middle ground with a re-engineering of the Unity8 buttons. They start of as just a little bit leveled above the background. When hovering above the buttons they receive a little more shadow and thus the 3D-look strengthens a bit more. 

![Normal Buttons](https://i.imgur.com/rMsJeF1.png?1)

### Hover
![Normal hover](https://i.imgur.com/aZoJX7Q.gif)

### Active
![Normal active](https://i.imgur.com/g3Xp4lV.gif)


## GtkToggleButton
![normal toggle](https://i.imgur.com/6C6qSVu.png)

### Hover
![Toggle hover](https://i.imgur.com/4iek6lX.gif)

### Active
![Toggle Active](https://i.imgur.com/NVBKWSz.png)

### Active hover
![Toggle active hover](https://i.imgur.com/hZdB3Pb.gif)

## GtkEntry
![Entry](https://i.imgur.com/Ea2RKKt.png)

### Hover
![Entry hover](https://i.imgur.com/Y5aFbE8.gif)

### Active
![Entry active](https://i.imgur.com/IrvFaWh.gif)

## GtkSpinButton
![Spinbutton](https://i.imgur.com/zCO6KGb.png)
![spinbutton horizontal](https://i.imgur.com/ng7RbXL.png)

### Hover
![Spinbtnhover](https://i.imgur.com/jcPPGFQ.gif)

### Active
![Spinbtn active](https://i.imgur.com/MqCA2nY.gif)

## GtkRadioButton
![radiobtn](https://i.imgur.com/3MqlPjn.png)

### Hover
![Radio hover](https://i.imgur.com/36nvt5r.gif)

## GtkRadioButton with Image
![Radioimg](https://i.imgur.com/2mp8I1A.png)

### Hover
![radioimghover](https://i.imgur.com/KBi5LiL.gif)

### Active
![radioimgactive](https://i.imgur.com/5I3qPrc.gif)

## GtkCheckButton
![Checkbtn](https://i.imgur.com/ADv5dZH.png)

### Hover
![chkbtnhover](https://i.imgur.com/jymPTbX.gif)

### Active
![chkbtnactive](https://i.imgur.com/B5ebkmR.gif)

## GtkSpinner
![Spinner](https://i.imgur.com/1ZmfQdZ.gif)

## GtkSwitch

### Hover
![Switchhover](https://i.imgur.com/giV21uT.gif)

### Active
![switchactive](https://i.imgur.com/ANyydz6.gif)

## GtkScale
![Scale](https://i.imgur.com/oWoc2Zl.png)

### Active
![Scaleactive](https://i.imgur.com/Ztp9ZiT.gif)
![Scaleprogress](https://i.imgur.com/ysfoIeE.gif)

## GtkNotebook
![notebook](https://i.imgur.com/WPGekGv.gif)

## GtkTreeView
![treeview](https://i.imgur.com/L1HtLgP.gif)

## GtkTextView
![Textview](https://i.imgur.com/hA47cUN.gif)

## GtkIconView
![Iconview](https://i.imgur.com/nHE44Au.gif)

## GtkToolbar

## GtkListBox
![listbox](https://i.imgur.com/o6XGozR.gif)

## Undershoots and overshoots
These indicate whether there is content that can be scrolled to. We use a transparent inset shadows instead of the dashed lines that you see in Adwaita.

![Undershoots](https://i.imgur.com/Xahwx7a.png)

## App Notifications
![Notifications](https://i.imgur.com/47XYwJ6.png)

## GtkPopover
![Popover](https://i.imgur.com/oupXnte.gif)

## Infobars
![inforbar1](https://i.imgur.com/rvkxreo.gif)
![Infobar2](https://i.imgur.com/naqH1BR.gif)

# GNOME-shell-theme