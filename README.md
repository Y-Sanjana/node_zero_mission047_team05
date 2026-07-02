# NODE ZERO — Stage 5: Mission 047

Unit Zero's watcher named a recording: `mission_047`. It logged this one to
a rosbag before everything went quiet.

## Setup

1. Clone this repo.
2. Inspect the bag:
   ```
   ros2 bag info mission_047
   ```
   One topic, one message — that's the whole bag.
3. Play it (terminal 1):
   ```
   ros2 bag play mission_047
   ```
4. In a **second terminal**, source your workspace and read the topic:
   ```
   ros2 topic echo /blackbox/telemetry --once
   ```

## When you're done

The message is the flag, plus what to grab for Stage 6. Keep it.
