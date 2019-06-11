# Octoprint + Flashforge Creator Pro + Cura

This is a repository to hold work related to getting the Flashforge Creator Pro 3d printer to work with Cura via Octoprint and the GPX plugin. There are various directions and notes around the internet of various ages and conflicting advice. None of them were clear and error-free. The goal of this repository is to collect and document, with the community, the best practices for getting the FFCP to work with Cura and Octoprint.

## Where we are
After more than a year of fiddling around, and some updates to the way cura handles extruders, I finally have a usable config that lets me print reliably: Slicing with cura, uploading the .gcode generated into octoprint, and sending it to the printer with help of the octoprint GPX plugin.

How I got here involves a lot of trial and error and help from some people who managed it before:
  * https://www.thingiverse.com/thing:3569113
  * https://3duniverse.org/2014/01/05/using-slic3r-flashforge-creator/
  * http://markwal.github.io/programming/2016/02/18/ffcp-start-and-end-gcode.html

(my detailed guide coming soon)

## Where we want to go
Cura has a mechanism to add printer configurations to their upstream sourcecode on github. I would like to work toward a goal of having all the bugs worked out in this process, so that we can submit the octoprint/gpx/ffcp combination as a printer in the new printer dialog in cura. https://github.com/Ultimaker/Cura/wiki/Adding-new-machine-profiles-to-Cura