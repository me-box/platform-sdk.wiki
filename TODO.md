# for mozfest (critical)

- [x] HOSTING
- [ ] load test
- [x] create notification node
- [x] show/hide function inputs and outputs
- [x] ensure screen re-render when resizing apps in databox
- [x] Move test screen to its own app to reduce clutter on the editor 
- [x] Check output of manifest meets with current spec
- [x] Support historical (non-mqtt) queries
- [x] Support actuation
- [x] Show other outputs in test app (e.g bulbs) - or show within editor?
- [x] Adjust x,y mouse pointer when screen has scrolled
- [x] Improve the load/save app workflow
- [ ] Add options for charts
- [x] Deal with init of charts (if init message is lost at start, then cannot format chart, but wasteful to send with every data update)
- [x] Make sure users can re-publish apps from repos that are not theirs
- [x] Remove mobile phone / Test manager - unless still needed / popout?
- [x] add support for deleting packages
- [x] browser testing - minimum safari/firefox/chrome
- [ ] tutorial on building apps
- [ ] input checks on app names, repos etc
- [x] if publish before save, ensure that repo is created/committed before container build
- [x] ensure can handle 0 tags when publishing
- [x] ensure re-publishing builds container from scratch
- [ ] when load saved repo then change name, disregard sha and create new app
- [x] get rid of mosquitto

# for mozfest (nice to have)
- [ ] differentiate between compulsory and non compulsory in input/output schemas
- [ ] screen cast tutorial
- [x] send reset on node end so ui knows to reset when testing
- [ ] Make it possible to annotate charts (e.g add lines to show interesting limits)
- [x] Add in the debug node
- [x] ensure that the inputs node works (or remove)
- [ ] support manual injection of data
- [x] Improve the 'function' node (analyse for syntax errors)
- [x] More data processors (e.g sentiment, data shaping)
- [x] Add section to allow users to import apps from other user repos
- [ ] change size of the port when come near to it.
- [x] ensure that clicking on icon on nodes in workspace still allows user to drag
- [x] Change the position of items on the mobile screen by adjusting position of item in flow? OR make a draggable grid in the webapp init to control layout.  This is the start of providing more control over the look and feel of apps running within databox companion app.
- [ ] Frontend for mock data creator
- [ ] Maps output
- [ ] Save ongoing local copy of current work
- [ ] undo
- [x] show format of the input data and expected outputs in functions
- [ ] pre-write function skeleton
  - select attributes of inputs outputs and have code generate (see quartz composer)
- [ ] support export templates for coders to take and build app

# mozfest example apps

Sentiment gauge – pull in tweets from mozfest, analyse for sentiment and output to a gauge chart!
Image manipulation - take picture and process (count faces? / analyse / warp)
Data charts (environmental sensors)
reveal next line of story when (shake phone / move smatchula / punch pressure sensor?) - show story (next line or appended) and annotated gauge.
dice image recognition - tie to two gauges.

# other improvements

- [ ] Show console.logs from node-red on the testing screens
- [ ] Make time series chart interactive - change max readings / toggle datasources
- [ ] skinning the dev environment to fully customise look (e.g unibox)
- [ ] make functions saveable and usable as nodes
- [x] support libraries - do npm install on container build
- [ ] show data rate
- [ ] lessons (screencasts) itegrated into dev envrionment
  - no-code tutorials
  - data viz tutorials 
  - code tutorials
  - export function tutorials      
- [ ] 'getting started' projects integrated into dev environnment
- [ ] ensure published projects can be shared as a link
- [ ] use json-schema to define function inputs and outputs
- [ ] do type checking / analysis of functions against jsonschema
- [ ] incorporate test data in datasource definitions
- [ ] reduce the size of nodered containers (test and production)
- [ ] full UI design for app output (see noodl for example approach)
- [ ] ability to split outputs from a node rather than assume whole object - this will make it easier to manage the flow of data through an app
- [ ] can we simulate data through an app clientside (i.e. without access to server)
- [ ] create automatic mappers to resolve incompatible inputs and outputs

#Bugs
- [ ] delete press on node edit bubbles to node underneath.
- [ ] if docker build dies (e.g. cannot create container because running) nodejs stops.

#UIBUIDLER STUFF

- [ ] create the option to save 'scenes' as things independent of flows
- [ ] pass in screen dimensions to functions
- [ ] get rid of app toolbar in live/test view
- [ ] save transform functions as things independent of flows
- [ ] overlay the transform outputs on objects in test mode