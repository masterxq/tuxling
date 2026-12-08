# Swipe direction

## Problem

Many apps put a vertical list inside an area that swipes sideways, such as the pages or tabs of a music player. A
swipe up the list that starts in a slight arc often turns the page instead of scrolling the list. Qt Quick checks each
axis on its own: whichever reaches the drag threshold (10 logical px) first takes the finger, and if both reach it in
the same touch event, the inner area wins. So the first few pixels decide: an arc that leans sideways at the start
turns the page, a fast swipe to the side whose first event is already far past the threshold scrolls the list, and the
fingertip, which rolls a few pixels in any direction when it touches down, can turn a tap into a swipe.

## Concept

![Swipe direction: Qt today and the proposal](swipe-direction.png)

The decision looks at both numbers together instead of at each axis alone:

- **Below 10 px nothing is decided**, as today. The threshold stays as it is.
- **Past 10 px the angle decides.** Right at 10 px a swipe within 20° of the horizontal goes sideways and one
  within 20° of the vertical goes vertical; between 20° and 70° it is still unclear. The further the finger has moved,
  the less a rolling fingertip can bend the angle, so the unclear band narrows and closes at 45° by 30 px.
- **From 30 px on the larger number wins**, so no swipe stays undecided for long.

A slightly curved swipe up the list stays in the list, and the rolling fingertip no longer picks a direction on its
own.
