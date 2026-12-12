# homebridge-petsure

A Homebridge plugin for [Sure Petcare](https://www.surepetcare.com/) that exposes your pets and (optionally) your cat flap to HomeKit.

This is a maintained fork of the original `homebridge-sure-petcare-platform`, updated for modern Homebridge (v1.6+ and v2) and current Node.js versions.

## Features

- **Pet occupancy sensors** - one per pet; shows whether the pet is inside or outside
- **Cat flap lock** (optional) - lock and unlock the flap from HomeKit, with battery level
- **Invert occupancy** - flip the inside/outside meaning if it reads the wrong way round
- Works with multiple flaps and multiple pets

## Requirements

- Homebridge `^1.6.0` or `^2.0.0-beta.0`
- Node.js `^18.20.4`, `^20.15.1` or `^22`
- A Sure Petcare account

## Installation

Via the Homebridge UI, search for `homebridge-petsure`, or from a terminal:

```
npm install -g homebridge-petsure
```

## Configuration

Use the plugin settings in the Homebridge UI, or add this to your `config.json`:

```json
{
  "platform": "PetSure",
  "name": "PetSure",
  "email": "you@example.com",
  "password": "your-password",
  "poll_interval": 30,
  "pet_occupancy": true,
  "occupancy_flipped": false,
  "enable_flap": true,
  "lock_mode": 1
}
```

| Option | Default | Description |
| --- | --- | --- |
| `email` | - | Sure Petcare account email |
| `password` | - | Sure Petcare account password |
| `poll_interval` | `30` | Seconds between refreshes (minimum 5) |
| `pet_occupancy` | `false` | Create an occupancy sensor for each pet |
| `occupancy_flipped` | `false` | Invert the occupancy state |
| `enable_flap` | `true` | Show the cat flap as a lock in HomeKit. Set to `false` if you only want occupancy sensors |
| `lock_mode` | `1` | Mode applied when locked from HomeKit: `1` In only, `2` Out only, `3` Fully locked |

### Notes

- If you turn `enable_flap` off after the flap was already added, remove the cached accessory from Homebridge (Settings -> Remove Single Cached Accessory), otherwise it will linger in HomeKit.
- The Sure Petcare API is unofficial. Very short poll intervals may trigger rate limiting (HTTP 429). 5-10 seconds works well in practice, and the hub itself only syncs to the cloud every few seconds anyway.
- The API only lets you read a pet's position, not set it, so occupancy cannot be changed from HomeKit.

## Changelog

### 1.0.1
- Fixed "This callback function has already been called" errors on the Lock Target State characteristic
- Fixed duplicate event listeners (`MaxListenersExceededWarning`) caused by re-wrapping accessories on every poll
- Polling now updates characteristics with `updateValue` so it no longer triggers the lock set handler
- Lock and battery reads are served from the polled cache, cutting API calls per poll cycle
- Added `enable_flap` option to hide the cat flap
- Homebridge v2 compatibility (`Battery` service, `updateReachability` removal)

## License

MIT
