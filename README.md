# Valaris Motorsport

**[Explore the live website](https://valaris-motorsport.vercel.app/) · [Try the cockpit demo](https://valaris-motorsport.vercel.app/#driver)**

I’m [Hedrick Epeh Orock](https://github.com/theo680), founder of Valaris. I built this interactive website to show what a racing driver might see through an augmented reality visor. The website is live. The helmet and driving guidance are concepts in development.

[![Valaris homepage featuring a carbon-fibre helmet with a glowing orange visor edge](images/homepage.png)](https://valaris-motorsport.vercel.app/)

## From the helmet to the driver’s seat

The helmet render shows where the optics sit. To explain why they matter, I wanted visitors to see a corner from the driver’s seat.

As you scroll, the helmet grows in front of the stationary text. The visor then opens directly into the interactive cockpit view, where you can switch the guidance on and off over the same stretch of track.

[![Cockpit simulation showing a braking marker on the approach to a right-hand bend](images/cockpit.png)](https://valaris-motorsport.vercel.app/#driver)

*In the [driver demo](https://valaris-motorsport.vercel.app/#driver), select **Brake** and toggle **AR overlay** to compare the sightlines.*

## Three details worth exploring

| [02 · Optical visor](https://valaris-motorsport.vercel.app/#hardware) | [03 · Sensor integration](https://valaris-motorsport.vercel.app/#hardware) | [04 · Processing architecture](https://valaris-motorsport.vercel.app/#hardware) |
| --- | --- | --- |
| ![Close-up of the optical visor](images/visor.png) | ![Camera integrated into the helmet brow](images/sensor.png) | ![Exploded view of the helmet and internal electronics](images/assembly.png) |
| Zoom in on the visor. | Inspect the camera above the visor. | See how the components fit together. |

The numbered controls stay the same size as the image zooms. That keeps the next selection within reach on a phone.

## One cue at a time

<img align="right" width="190" src="images/mobile.png" alt="Mobile simulation with a right-turn cue and four selectable corner stages">

I split the [visor simulation](https://valaris-motorsport.vercel.app/#software-goal) into four moments. A turn arrow appears on approach, a marker signals the braking point, chevrons guide turn-in, and the display clears on exit.

On mobile, the cue sits over the driver image and the controls sit below it. You can pause the sequence or jump to any stage to inspect the change.

**My role**  
I led the product concept, visual direction and interaction design. I used AI-assisted development to build and refine the responsive website.

**Built with**  
React, TypeScript, Vite, GSAP ScrollTrigger and Motion. Hosted on Vercel.

<br clear="right">

## A question for simulator testing

Would drivers glance away from the track less often with the overlay on? A simulator study could compare glance frequency and braking consistency across runs with and without guidance.

[Connect with me on LinkedIn](https://www.linkedin.com/in/hedrick-epeh-orock-41789a263/) · [Explore partnership opportunities](https://valaris-motorsport.vercel.app/#partnership)
