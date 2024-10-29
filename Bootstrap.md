## What is Bootstrap (5)?
Bootstrap is a front-end, CSS & Javascript framework for making mobile-first, responsive websites.
Includes pre-made components - navbars, modals, tabs, tooltips, buttons, accordions & more.
Comes with a responsive, 12-column, CSS grid system for layouts.
Easy to customize & also ensures browser compatibility (for supported browsers).

## Elements 
- ```<h1> - <h6>``` Bootstrap 5 styles HTML headings with a bolder font-weight and a responsive font-size. (You can also use ```.h1 to .h6``` classes on other elements to make them behave as headings if you want).
- The ```<small>``` element (and ```.small``` class) is used to create smaller, secondary text in heading.
- The ```<mark>``` element (and ```.mark``` class) will style the background color yellow and add some padding.
- The ```<abbr>``` will style the element with a dotted border bottom and a cursor with a quistion mark on hover. 

## Classes
- The class ```.display-1``` to ```.display-6``` are headings used to stand out more than normal headings (larger font-size and lighter font-weight)
- The ```.container``` class provides a responsive Fixed width container.
- The ```.container-fluid``` class provides a full width container, spanning the entire width of the viewport. 

### Padding.
- The ```.p-3``` adds padding on all sides of the element.
- The ```.pt-3``` adds padding to the top.
- The ```.pb-3``` adds padding to the bottom.
- The ```.ps-3``` adds padding to the start (left in left-to-right languages).
- The ```.pe-3``` adds padding to the end (right in left-to-right languages).
- The ```.py-3``` adds padding to the top and bottom.
- The ```.px-3``` adds padding to the left and right. 
- The ```{size}``` in these classes typically ranges from ```0``` to ```5```, with ```0``` representing no padding and ```5``` representing the largest padding value in bootstrap.   

### Grid.
The Bootstrap grid provides a 12-column responsive structure, customizable at different screen sizes, letting you build layouts that adapt from desktops to mobile devices easily.

![2024_10_29_13_15_26_Bootstrap_5_Grid_Basic_og_3_flere_sider_Profil_1_Microsoft_Edge](https://github.com/user-attachments/assets/007d7d65-0fde-49ae-ac21-2d023c0ba72b)
By assigning column classes, you control how much space each column takes within a row.
For instance, .col-6 would occupy half the row width (6 out of 12 columns), while .col-4 would occupy one-third (4 out of 12).

The Bootstrap 5 grid system has six classes:
- ```.col-``` (extra small devices - screen width less than 576px)
- ```.col-sm-``` (small devices - screen width equal to or greater than 576px)
- ```.col-md-``` (medium devices - screen width equal to or greater than 768px)
- ```.col-lg-``` (large devices - screen width equal to or greater than 992px)
- ```.col-xl-``` (xlarge devices - screen width equal to or greater than 1200px)
- ```.col-xxl-``` (xxlarge devices - screen width equal to or greater than 1400px)

```.col``` alone lets columns auto-adjust to fit equally within the row & combining ```.col``` with specific sizes lets Bootstrap fill in the rest of the row equally.

## Rem
```rem```: Root-relative unit based on the <html> font size (```1rem``` = root font size, typically 16px by default).
