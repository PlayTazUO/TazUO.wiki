# Command Line Launch Arguments

This section details the various command line arguments accepted by the client.

---

## Settings Overrides

The following options can be provided to override values present in `settings.json`

### `-settings`

**Number of arguments:** _1_

**Expected format:**`-settings "/absolute/path/to/settings.json"`

**Default when omitted:** `./settings.json`

**Example:** `-settings "/home/tazuo/settings.json"`

**Function:**

Instructs the client to load a specific configuration file.

For more information, please see [this page](https://tazuo.org/?q=using+different+setting+files+with+one+tuo+install)

---

#### `-username`

**Number of arguments:** _1_

**Expected format:**`-username your_username`

**Example:** `-username SomeoneAwsome`

**Function:**

Sets the username for the current session

---

### `-password`

**Number of arguments:** _1_

**Expected format:**`-password your_password`

**Function:**

Sets the password for the current session

---

### `-password_enc`

**Number of arguments:** _1_

**Expected format:**`-password_enc "your_encrypted_password"`

**Example:** `-password "1-DEADBEEF"`

**Function:**

Sets the password for the current session.

***Note*** that the given password must already be encrypted.

---

### `-ip`

**Number of arguments:** _1_

**Expected format:**`-ip "server_ip"`

**Example:** `-ip "123.12.12.1"`

**Function:**

Sets the server IP for the current session

---

### `-port`

**Number of arguments:** _1_

**Expected format:**`-port 0-65535`

**Example:** `-port 2593`

**Function:**

Sets the server's, port (i.e., the destination port the client should connect to) for the current version.

---

### `-filesoverride` / `-uofilesoverride`

**Number of arguments:** _1_

**Expected format:**`-filesoverride "/absolute/path/to/override.xml"`

**Example:** `-filesoverride "/home/tazuo/uofiles_override.xml"`

**Function:**

Allows overriding _UO_ game files.

The file given as an argument will be parsed in a key-value manner (similar to an `ini` file) with each row representing
an overriden file.

An example of such override file could be:

```ini
Gumpart.mul=/home/tazuo/gumps/awsome-gumps.mul
skills.mul=/home/tazuo/skills/secret-skills.mul
```
> [!CAUTION]
> This is an advanced feature. Improper use can cause various issues including crashes

---

### `-ultimaonlinedirectory` / `-uopath`

**Number of arguments:** _1_

**Expected format:**`-ultimaonlinedirectory "/absolute/path/to/ultima_online"`

**Example:** `-uopath "/home/ultima/ultima"`

**Function:**

Sets the path to the _Ultima Online_ installation directory

---

### `-profilespath`

**Number of arguments:** _1_

**Expected format:**`-profilespath "/absolute/path/to/profiles"`

**Default when omitted:** `./Data/Profiles`

**Example:** `-profilespath "/home/tazuo/profiles"`

**Function:**

Sets the path to the directory holding user profiles

---

### `-clientversion`

**Number of arguments:** _1_

**Expected format:**`-clientversion "7.0.18.1"`

**Example:** `-clientversion "7.0.18.1"`

**Function:**

Sets the client version.

Sent to the server upon entering the world.

---

### `-lastcharactername` / `-lastcharname`

**Number of arguments:** _1_

**Expected format:**`-lastcharactername "MyLastChar"`

**Example:** `-lastcharname "SirLancelot"`

**Function:**

Sets the last used character name.

Depending on configuration, this option can be used to directly log in select a specific character.

---

### `-lastservernum`

**Number of arguments:** _1_

**Expected format:**`-lastservernum 1`

**Example:** `-lastservernum 2`

**Function:**

Sets the index for the last used server.

This argument is used only as a fallback and only when a server cannot be matched by name.

For example, if your configuration specifies server _X_ but server has been renamed to _Y_, name matching will fail and the client will fall back to the index set here.

---

### `-last_server_name`

**Number of arguments:** _1_

**Expected format:**`-last_server_name "ServerName"`

**Example:** `-last_server_name "NowhereInParticular"`

**Function:**

Sets the last selected server name.

Depending on configuration, this option can be used to directly log into a specific server

---


### `-fps`

**Number of arguments:** _1_

**Expected format:**`-fps 60`

**Example:** `-fps 60`

**Function:**

Sets the target framerate (Frames Per Second).

The value is parsed as an integer and **clamped** between `12` and `1000`.

---

### `-saveaccount`

**Number of arguments:** _1_

**Expected format:**`-saveaccount true|false`

**Default when omitted:** `false`

**Example:** `-saveaccount true`

**Function:**

Controls whether account details are saved into the settings file

---

### `-autologin`

**Number of arguments:** _1_

**Expected format:**`-autologin true|false`

**Example:** `-autologin true`

**Function:**


Instructs the client to automatically continue with server and character selection after the login screen.

---

### `-reconnect`

**Number of arguments:** _1_

**Expected format:**`-reconnect true|false`

**Default when omitted:** `false`

**Example:** `-reconnect true`

**Function:**

Controls automatic reconnection upon error

---

### `-reconnect_time`

**Number of arguments:** _1_

**Expected format:**`-reconnect_time 5000`

**Example:** `-reconnect_time 2000`

**Function:**

Sets the reconnect attempt interval, in milliseconds.

Effective only when `reconnect` is enabled.

---

### `-login_music` / `-music`

**Number of arguments:** _1_

**Expected format:**`-login_music true|false`

**Example:** `-login_music true`

**Function:**

Enables or disables login screen music

---

### `-login_music_volume` / `-music_volume`

**Number of arguments:** _1_

**Expected format:**`-login_music_volume 80`

**Example:** `-login_music_volume 80`

**Function:**

Sets the login screen music volume, specified as a value from 0 to 250, where 250 represents full volume.

---

### `-fixed_time_step`

**Number of arguments:** _1_

**Expected format:**`-fixed_time_step true|false`

**Example:** `-fixed_time_step true`

**Function:**

Controls whether the client's game loop will attempt to use a fixed time step by way of a heuristic algorithm.

> [!WARNING]
> This is feature is experimental and is currently disabled

---

### `-plugins`

**Number of arguments:** _1_

**Expected format:**`-plugins "plugin1,plugin2"`

**Example:** `-plugins "Razor/RazorEnhanced.exe",ClassicAssist/ClassicAssist.dll`

**Function:**

Sets the list of plugins to load.

Plugins should be provided as a comma separated list of file names (including extension) and
the files should be present inside the `Data/Plugins` folder

---

### `-use_verdata`

**Number of arguments:** _1_

**Expected format:**`-use_verdata true|false`

**Example:** `-use_verdata true`

**Function:**

Instructs client to read the `verdata.mul` and use it to patch the currently loaded game.

This procedure may affect maps, tiles, gumps and so forth.

A valid `verdata.mul` file must be present in the _Ultima Online_ installation directory.

> [!CAUTION]
> This is an advanced feature. Improper use can cause various issues including crashes

---

### `-maps_layouts`

**Number of arguments:** _1_

**Expected format:**`-maps_layouts "MapHeight,MapWidth;MapHeight,MapWidth"`

**Example:** `-maps_layouts ""`

**Function:**

Allows overriding default map sizes.

Overrides are provided as pairs of `Width` and `Height`, separated by a semicolon (`;`).

**Note that order is important.**
The first entry is map `0`, the next one is map `1` and so forth.

Standard maps are:
* `0` -> `Fel`
* `1` -> `Tram`
* `2` -> `Ilshenar`
* `3` -> `Malas`
* `4` -> `Tokuno`
* `5` -> `TerMur`


> [!CAUTION]
> This is an advanced feature. Improper use can cause various issues including crashes

---

### `-encryption`

**Number of arguments:** _1_

**Expected format:**`-encryption 1`

**Example:** `-encryption 1`

**Function:**

Instructs the client to use a specfic encryption.

Available options are:

* `0` -> `NONE `
* `1` -> `OLD_BFISH `
* `2` -> `BLOWFISH__1_25_36 `
* `3` -> `BLOWFISH `
* `4` -> `BLOWFISH__2_0_3 `
* `5` -> `TWOFISH_MD5 `


> [!WARNING]
> This is an advanced feature. Improper use can prevent client from communicating with the server

---

### `-force_driver`

**Number of arguments:** _1_

**Expected format:**`-force_driver 0|1|2`

**Example:** `-force_driver 1`

**Function:**

Instructs the client to use a specific graphics driver.
* `1` -> `OpenGL`
* `2` -> `Vulkan`
* Any other value -> Default driver

---


### `-language`

**Number of arguments:** _1_

**Expected format:**`-language RUS|FRA|DEU|ESP|JPN|KOR|PTB|ITA|CHT|ENU`

**Example:** `-language ITA`

**Function:**

Sets the UI language.

Accepted values (case-insensitive):

* `ENU`
* `RUS`
* `FRA`
* `DEU`
* `ESP`
* `JPN`
* `KOR`
* `PTB`
* `ITA`
* `CHT`
* Any other value will result in `ENU` being used

---

## Configuration


### `-highdpi`

**Number of arguments:** _0_

**Expected format:**`-highdpi`

**Example:** `-highdpi`

**Function:**

Instructs the client to treat the graphics output as a "High DPI" device.
May improve window sizing and scaling for high resolution monitors.

This setting directly maps into the environment variable _[FNA_GRAPHICS_ENABLE_HIGHDPI](https://fna-xna.github.io/docs/7%3A-FNA-Environment-Variables/#fna_graphics_enable_highdpi)_.

---

### `-skiploginscreen`

**Number of arguments:** _0_

**Expected format:**`-skiploginscreen`

**Example:** `-skiploginscreen`

**Function:**

Instructs the client to skip the login screen and connect using the provided credentials

---

### `-no_server_ping`

**Number of arguments:** _0_

**Expected format:**`-no_server_ping`

**Example:** `-no_server_ping`

**Function:**


Instruct the client to not ping the server during server selection in the login screen

---

### `-zlib`

**Number of arguments:** _0_

**Expected format:**`-zlib`

**Example:** `-zlib`

**Function:**

Forces usage of the managed `Zlib` implementation.

See [this page](./Managed-Zlib.md) for more information.



> [!IMPORTANT]
> The managed implementation generally provides better compatability at the cost of lesser performance

---

## Debugging & Diagnostics


---

### `-debug`

**Number of arguments:** _0_

**Expected format:**`-debug`

**Example:** `-debug`

**Function:**

Enables debug mode for the environment.

Can be used to unobtrusivley diagnose certain client issue.

> [!WARNING]
> Debug mode increases the number of logs written and can impact performace

---

### `-profiler`

**Number of arguments:** _0_ **or** _1 (optional)_

**Expected format:**`-profiler` or `-profiler true|false`

**Example:** `-profiler`

**Function:**

Enables the profiler.
Can be used to unobtrusivley diagnose certain client issue.

Passing no value or an empty (`""`) one will result in the profiler being enabled.

> [!WARNING]
> The profiler increases the number of logs written and can impact performace

---

### `-packetlog`

**Number of arguments:** _0_ **or** _1 (optional)_

**Expected format:**`-packetlog` or `-packetlog "0x1A,0x2B"`

**Example:** `-packetlog "0x1,0xA,0xFF"`

**Function:**

Enables packet logging.

When a value is provided only the specified packet types will be traced.

Values should be provided as comma-separated hexadecimal numbers.
Provided numbers are trimmed and accept an optional `0x` prefix.

Example valid values: `0x1A`, `1A`, `FF`.

For more information, see [Packet Logging in TazUO](./Packet-Logger.md)

---

### `-skipserverselect`

Skips the server select screen if only one server is available.