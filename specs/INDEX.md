# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## platforms

- `booking-extranet-intake` — Booking intake plugin: userscript on the extranet page fills the fiche (guest, party, booking number, payment block). Code: `server/src/plugins/booking-intake/intakeService.js`, `server/src/plugins/booking-intake/pageParser.js`.
