DayZ Boosted Full Mags XML Mod Changelog & Terms Of Use

This XMl mod will make new spawns of weapon magazines spawn full, and they'll be more of them ( approx 2x), apart from Sakhal. I've had problems with the Loot Economy on Sakhal 
crashing when too many items are added. This could just be a console thing, so feel free to experiment.

This is part of scalespeeder gamings modular loot / CLE modding system, which is designed to be update independant, simple to install  and highly customizable.

Limited Testing on PC Chernarus Local Server DAYZ  Version 1.29 May 2026.

Designed to work with PC, PlayStation & Xbox DayZ Community Servers, for all maps.

Created by @scalespeeder. Please report bugs & errors to scalespeeder@gmail.com with screenshots.

TERMS OF USE
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS
OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN
AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH
THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Using these modded xml files could break the functioning of your DAYZ server, requiring a reinstall that would wipe
all player progress.

Using these modded xml files neccessitates increased regular restarts to prevent server crashing.

It is suggested you thoroughly test your server after applying these files to ensure proper
functioning of your server.

-----------------------

PLEASE READ THE INSTRUCTIONS ON HOW TO INSTALL THESE FILES

To download the files from Github click the green "code" button, then "download zip" then extract the files to your local PC.

-----------------------

Stop your server.

On console you already have a "custom" folder inside the mission folder on your server. ON PC YOU MUST MAKE ONE, eg: mpmissions\dayzOffline.chernarusplus\custom

Now upload the files, according to the map you're server is running:

guns-chernarus-boosted-full-mags-types.xml

guns-livonia-enoch-boosted-full-mags-types.xml

guns-sakhal-full-mags-types.xml

into your custom folder.

Next open up your vanilla cfgeconomycore.xml, and near the bottom, above the closing

</economycore>

tag,

paste this for Chernarus:

	<ce folder="custom">
	<file name="guns-chernarus-boosted-full-mags-types.xml" type="types" />
	</ce>


If you are already using files to append your vanilla mission files, it should look something like this:

<ce folder="custom">
	<file name="some-other-types-file.xml" type="types" />
	<file name="some-other-events.xml" type="events" />
	<file name="guns-chernarus-boosted-full-mags-types.xml" type="types" />
	<file name="some-other-messages.xml" type="messages" />
	<file name="some-other-globals.xml" type="globals" />
	</ce>
	
	
paste this for Livonia / Enoch:

	<ce folder="custom">
	<file name="guns-livonia-enoch-boosted-full-mags-types.xml" type="types" />
	</ce>


If you are already using files to append your vanilla mission files, it should look something like this:

<ce folder="custom">
	<file name="some-other-types-file.xml" type="types" />
	<file name="some-other-events.xml" type="events" />
	<file name="guns-livonia-enoch-boosted-full-mags-types.xml" type="types" />
	<file name="some-other-messages.xml" type="messages" />
	<file name="some-other-globals.xml" type="globals" />
	</ce>
	
	
paste this for Sakhal:

	<ce folder="custom">
	<file name="guns-sakhal-full-mags-types.xml" type="types" />
	</ce>


If you are already using files to append your vanilla mission files, it should look something like this:

<ce folder="custom">
	<file name="some-other-types-file.xml" type="types" />
	<file name="some-other-events.xml" type="events" />
	<file name="guns-sakhal-full-mags-types.xml" type="types" />
	<file name="some-other-messages.xml" type="messages" />
	<file name="some-other-globals.xml" type="globals" />
	</ce>

Save the file.

Upload where necessary.
	
Vailidate your edited files to check you haven't made any mistakes with https://www.xmlvalidation.com/

Restart your server & changes should start to take effect. How quickly will depend on the population of your server, as the old mags and weapons with mags get replaced.

----------

Dominus vobiscum! scalespeeder

GOOD LUCK!