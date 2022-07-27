## Topics

### GCM Moist Forcing in PAM == GCM column keeping CRM in similar state

#### Conundrum 1: How to force moist mass
* Because SAM uses moist static energy, GCM forcing of sam1mom can dump all moist mass into water vapor and force the CRM to reallocate it during the simulation.
* PAM, however, uses temperature and moist masses.
  - If you try to force PAM by dumping all moist mass into water vapor, you essentially are evaporating it out, which implies a commensurate cooling.
  - Thus, you would have to dump all moist mass into water vapor **and** lower the forcing temperature appropriately
  - And when forcing, you are constantly pumping in water vapor, which will force condensation + heating, and you're constantly cooling the mean profile.
  - So there's this unphysical (in my opinion) "tug of war" between forcing condensation + heating and forcing cooling at the same time.
  - The order of application would likely be:
    1. Apply GCM forcing into an unphysical state
    2. Then rely on micro to correct it into a physical state
  - This **might** work, and we can try it, but it feels wrong.

Here are some of our options:
* Option 1:
  - Do what was mentioned above: GCM forcing places PAM into an unrealistic state, and micro then corrects it each CRM physics time step
* Option 2:
  1. Dump the current GCM column moist mass into water vapor
  2. Cool the column temperature appropriately
  3. Apply P3 to the new GCM column to correct it and create an appropriate collection of vapor, liquid, ice, ice-rime mass
  4. Force each of the moist masses separately
* Option 3:
  - Same as option 2, but omit steps (i) and (ii).

#### Conundrum 2: How / Whether to force Number concentration (for liquid, ice) and Volume (for ice-rime)

I honestly don't know enough about what number concentration even is to make an intelligent statement here, but I have a couple of sketches below:
* Option 1: If we use Option 2 or 3 above, we might be able to force a physically meaningful number concentration
* Option 2: Leave it alone and assume the changes in moist masses will lead to physically appropriate number concentrations


## Is height coord causing problems with P3 and SHOC (e.g., work on pressure change)

## Meeting Information
[Join Microsoft Teams Meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_OWNiYmVjMDItZjg2NS00MDZlLWEzMTgtNmY1YTgzNTQ1MmQw%40thread.v2/0?context=%7b%22Tid%22%3a%22db3dbd43-4c4b-4544-9f8a-0553f9f5f25e%22%2c%22Oid%22%3a%2284b1d1e8-fcd2-42fd-b395-099db3cf2fa8%22%7d)

tel:+1 469-208-1511

Conference ID: 159 386 721#

[Local numbers](https://dialin.teams.microsoft.com/46dc35c2-4730-4afa-969a-8197409b8718?id=159386721) | [Reset PIN](https://mysettings.lync.com/pstnconferencing) | [Learn more about Teams](https://aka.ms/JoinTeamsMeeting) | [Meeting options](https://teams.microsoft.com/meetingOptions/?organizerId=84b1d1e8-fcd2-42fd-b395-099db3cf2fa8&tenantId=db3dbd43-4c4b-4544-9f8a-0553f9f5f25e&threadId=19_meeting_OWNiYmVjMDItZjg2NS00MDZlLWEzMTgtNmY1YTgzNTQ1MmQw@thread.v2&messageId=0&language=en-US)