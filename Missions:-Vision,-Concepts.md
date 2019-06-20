Some thought on Missions.

## Proposed Flow

Now with shitty lo-fi mock ups!

### 1 Mission Start

![image](https://user-images.githubusercontent.com/8302491/59839138-7caead80-9350-11e9-95cb-ac9126b6ec13.png)

#### Elements: 
 - A: The selected mission name
 - B: Button to open Mission Select Menu (1B)
 - C: Start button to go to the next step

### 1B Mission Select (Menu)

![image](https://user-images.githubusercontent.com/8302491/59839233-9d770300-9350-11e9-8089-8b3d795acf73.png)

#### Elements:
 - P: Page title
 - Q: Cancel button, returns to Mission Start (1)
 - R: [REMOVED]
 - S: Missions List Shows Mission titles and descriptions, along with ability to select (button). On selection, we update the selected mission and return to Mission Start (1)

### 2 Scramble Step

![image](https://user-images.githubusercontent.com/8302491/59839431-e6c75280-9350-11e9-87cd-c20d9bad5919.png)

#### Elements:
 - Z: Cancel Button; sets isCancel to true and moves to Results Step (5) Or returns to Mission Start Step (1)
 - D: Scramble to complete with current step highlighted, OR completed steps removed, AND/OR completed steps greyed out

#### Notes:
 - If the user makes a bad movement, the opposite of their movement is added to the beginning of the scramble.

### 3 Countdown Step

![image](https://user-images.githubusercontent.com/8302491/59839455-f0e95100-9350-11e9-9893-931b649953d8.png)

#### Elements:
 - Z: Cancel Button; sets isCancel to true and moves to Results Step (5) Or returns to Mission Start Step (1)
 - E: Countdown in seconds.
 - F: Start button, if enabled; skips to next step Solving (4)

#### Notes: 
 - If user moves during countdown we have 2 choices: 1) We start the cube immediately, moving to Solving (4) or 2) we moves to Results Step (5) with isFailed = true 
 - On time up, move to Solving (4)

### 4 Solving Step (Objectives)

![image](https://user-images.githubusercontent.com/8302491/59839486-fba3e600-9350-11e9-8eaf-cdfa3089f8f9.png)

#### Elements:
 - Z: Cancel Button; sets isCancel to true and moves to Results Step (5) Or returns to Mission Start Step (1)
 - G: Step title
 - H: Active time since beginning of Solving Step
 - J: Stepper displaying all steps in the mission

#### Notes:
 - When the user completes all required objectives, move on to Results Step (5) with isSuccess = true

### 5 Results Step

![image](https://user-images.githubusercontent.com/8302491/59839524-078fa800-9351-11e9-8539-045b61549cab.png)

#### Elements: 
- K: Title and background color based on isCancel, isSuccess, isFail
- M, N: Cancel / OK button, both go back to Mission Start (1)
- L: Stats. Shows user stats for this mission and possibly compared to prior runs of the same mission

#### Notes: 
 - Once we reach this step, we stop all timers set up stats, etc. 
 - We also save in Mission History
 - On window close, we reset the MissionContext values to their defaults, except for selectedMission

## Data structure for missions and objectives

```ts


type MissionShape = {
  // does the cube need to be solved before starting mission ? 
  forceSolvedStart: Boolean,
  // does this mission require a scramble step?
  scramble: Boolean,
  // if present, replaces the default scramble generator
  scrambleFunction?: Function,
  // if present, the number of seconds countdown before mission starts 
  // if 0, no countdown
  // if null || undefined, use User defined default or 15s
  countdown?: Number,
  // the objectives to be completed to solve the mission
  objectives: Array<ObjectiveShape>,
  // a sort function given to assign the order of the objectives, otherwise ordinal value will be used
  objectiveOrder?: Function,
  // a unique id for the mission
  id: String,
  title: String,
  // shown in the menu when selecting missions
  description: String,
  // HTML shown in a modal when the mission is first engaged
  introHtml: String,
  
}

type ObjectiveShape = {
  name: String,
  /**
   * A function to check whether the cube is complete
   * The idea is that each objective should be able to be checked as a function 
   * of either the cube's block state or the moveHistory
   * thus each check can be passed the same arguments
   *  (blocks, moveHistory) => { return true || false }
   */
  check: Function,
  // can the user disable this step and still complete the mission?
  isOptional: Boolean,
};
```


## Data structure for mission context

```ts
type MissionContextShape = {
  selectedMission: Object,
  movementHistory: Array<MovementHistoryItem>,
  // better in usercontext?
  // missionHistory: Array<MissionHistoryItem>,
  scrambleHistory: Array<MovementHistoryItem>,
  scrambleStep: String,
  // computed properties
  // tps: Number,
  // how to calculate ? 
  // fluidity: Number,
  objectiveTimes: Array<Number>,
  countdownStartTime: Number,
  countdownComplete: Boolean,
  startTime: Number,
  endTime: Number,
  didFail: Boolean,
  didComplete: Boolean,
  didCancel: Boolean,
}

type MovementHistoryItem = {
  // the turn string
  value: String, 
  // the time stamp (time in ms from start?)
  time: Number
}

// To be used to user context ? 
type MissionHistoryItem = {
  id: String,
  movementHistory: Array<HistoryItem>, 
  objectiveTimes: Array<Number>,
  tps: Number,
  fluidity: Number
}

```

