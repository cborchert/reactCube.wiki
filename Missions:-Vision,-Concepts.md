Some thought on Missions.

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

