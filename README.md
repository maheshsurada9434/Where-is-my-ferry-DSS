# Where is my Ferry — DSS Port Blair

Live ferry status for Port Blair harbour, worked out from the DSS timetable.

- **Where are you going?** Pick Bambooflat, Phoenix Bay, Hopetown, Chatham or Dandus Point and see every jetty you can leave from, the next ferry with a countdown, and every sailing today with its live status.
- **Spot your ferry:** every boat (MV PILOBHABI, MV NORTH BAY, MV MUS, MV DUGONG, MV SHER ALI, MV PADAUK and the others) with what it is doing right now.
- **Live running status:** tap a ferry for its whole day as a timeline of jetty calls, with a moving marker and a realistic animated scene: loading, casting off, at sea, arriving and unloading, in the light of the hour (dawn, day, dusk, night).

Positions come from the timetable and the usual crossing times, not from GPS, so delays from weather or tide do not show.

The page is `index.html`; the pictures it uses (ferries, jetties, hills, people, vehicles) are in `img/`, so keep the two together. GitHub Pages serves it from `main`, root. To try it on a computer, run `python3 -m http.server` in this folder and open http://localhost:8000 (opening the file directly blocks the water effect).

The pictures are 3D models made for this page; the human figures are based on the MakeHuman base mesh (CC0).

Created by Mahesh Surada, DSS Staff, Port Blair.
