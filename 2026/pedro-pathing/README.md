# Pedro Pathing

Pedro Pathing is the path-following library the Xavier teams use for autonomous (it replaced Road Runner starting in late 2025). This page is the team's quick guide. The official documentation is the final word: <https://pedropathing.com/docs/pathing>

> Status: **DRAFT** for review by a mentor before it is added to the repository. Code snippets follow the Pedro 3 documentation and the `2026-Falcons-Quickstart` template; build and test them on a real robot before relying on them.

## 1. Start from the team template

Do **not** add Pedro to an old project by hand. Create a new repository from the template (GitHub: *Use this template* → *Create a new repository*, owner `FullMetalFalcons`):

- `2026-Falcons-Quickstart` (current)

It is the FTC SDK plus Pedro Pathing, Panels, a ready-to-run `FalconsTeleop` and the Pedro tuners. The Pedro Gradle libraries are `com.pedropathing:revhub` and `com.pedropathing:tuning` (see `build.dependencies.gradle`).

You need a recent Android Studio (for the 2026–27 SDK: Narwhal 3 Feature Drop or later). See the [laptop setup guide](../../2024/onboarding/laptop_setup_README.md).

## 2. What is in the template

| File (under `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`) | Purpose |
|---|---|
| `pedro/Constants.java` | **Robot-specific settings.** Motor names and directions, localizer (goBILDA Pinpoint) settings, Foresight values. `Constants.create(hardwareMap)` builds the `Follower`. |
| `pedro/Tuning.java` | Where you register the tuner programs (starts empty: `// Tuners go here`). |
| `pedro/procedures/` | Tuners and tests that come with Pedro (Mecanum, Pinpoint, OTOS, OctoQuad, two/three-wheel, Foresight, Tests). |
| `FalconsTeleop.java` | Simple mecanum TeleOp that reads motor names from `Constants`. |

## 3. Set up your robot (Constants)

Open `pedro/Constants.java` and change:

1. **Drive motors:** the four names must match your Control Hub configuration exactly. The template uses `left_front`, `left_back`, `right_front`, `right_back`.
2. **Motor directions:** set each to `FORWARD` or `REVERSE` so that positive power drives the robot forward. (Template: left side `REVERSE`, right side `FORWARD`.)
3. **Pinpoint:** the device name (`pinpoint`), the X and Y pod offsets, and the pod directions.

Never edit `FtcRobotController`; all team code goes in `TeamCode`.

## 4. Tune the robot (AutoTune)

Pedro 3 tunes from a web page hosted by the robot itself.

1. In `Tuning.java`, add the tuner(s) you need, for example the Foresight tuner:

   ```java
   @Tuner
   public static Procedure foresightTuner() {
       return new ForesightTuner(
           (hardwareMap) -> new PinpointLocalizer(hardwareMap, Constants.localizerConfig),
           (hardwareMap) -> new Mecanum(hardwareMap, Constants.drivetrainConfig));
   }
   ```
2. Build and deploy to the Control Hub, with the laptop connected to the robot's Wi-Fi.
3. Open **http://192.168.43.1:10158** in a browser and choose the procedure.
4. Tune **in this order**: drivetrain constants → localizer → Foresight.
5. **Test the localizer:** run the *Tests* procedure, choose *Localization*, push the robot by hand. The position starts at (0, 0); moving forward must **increase x**, and strafing left must **increase y**. If not, fix the pod directions in `Constants`.

Give the robot room: the Foresight tuning drives forward, strafes and spins on its own. Keep hands and cables clear and be ready to press Stop.

Pedro's tuning pages: <https://pedropathing.com/docs/pathing/tuning>

## 5. Field coordinates

Pedro uses its **own** coordinate system, not the FTC SDK one:

- Origin is the **bottom-left** corner of the field; the field is 144 in × 144 in.
- x increases to the **right**, y increases **up** the field.
- Heading 0° faces right, 90° faces up, 180° faces left. Counter-clockwise is positive.

If you must convert an FTC-coordinate pose: `x = ftcY + 72`, `y = 72 - ftcX`, `heading = ftcHeading - π/2`.

## 6. Your first autonomous

Based on the Pedro guide (<https://pedropathing.com/docs/pathing/guide/setting-up-auto>). Put the file in `TeamCode`, matching your package name.

```java
import static com.pedropathing.api.Paths.*;

import com.pedropathing.api.PoseFactory;
import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.pedropathing.paths.Path;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import org.firstinspires.ftc.teamcode.pedro.Constants;

@Autonomous(name = "Example Auto")
public class ExampleAuto extends OpMode {
    private Follower follower;
    private final PoseFactory p = PoseFactory.degrees();

    private final Pose startPose = p.of(24, 24, 0);   // x, y, heading (degrees)
    private final Pose park      = p.of(48, 48, 90);

    private Path parkPath() {
        return line(startPose, park).linear(startPose, park);
    }

    @Override public void init() {
        follower = Constants.create(hardwareMap);
        follower.setPose(startPose);      // must match where the robot is really placed
    }
}
```

- `line(a, b)` is a straight path; `curve(a, control, b)` is a Bézier curve whose middle pose shapes the curve.
- `.linear(start, end)` turns the robot's heading smoothly from the start heading to the end heading. With no interpolation the robot faces the direction it drives (tangential).
- **Always call `follower.update()` every loop.** Nothing moves without it.

### Following several paths: use Ivy

Ivy is Pedro's small command framework. It avoids hand-written state machines and the bug of starting the next path before the last one ends. Install it first (see the Ivy documentation).

```java
@Override public void init() {
    Scheduler.reset();
    follower = Constants.create(hardwareMap);
    follower.setPose(startPose);
    follower.update();
}

@Override public void start() {
    schedule(sequential(
        follow(follower, startToScore()),
        // mechanism commands go here
        follow(follower, parkPath())
    ));
}

@Override public void loop() {
    follower.update();
    Scheduler.execute();
}
```

Imports for the Ivy version: `com.pedropathing.ivy.Scheduler`, `static ...Scheduler.schedule`, `static com.pedropathing.ivy.groups.Groups.sequential`, `static com.pedropathing.ivy.pedro.PedroCommands.follow`.

Full examples: <https://pedropathing.com/docs/pathing/guide/auto-usage>

## 7. TeleOp with the follower

Robot-centric (as in the Pedro guide):

```java
@Override public void init() { follower = Constants.create(hardwareMap); }

@Override public void loop() {
    follower.manual(-gamepad1.left_stick_y, gamepad1.left_stick_x, gamepad1.right_stick_x);
    follower.update();      // still required every loop
}
```

Field-centric (the robot's heading comes from the localizer):

```java
DrivePowers powers = ManualDrive.fieldCentric(
        -gamepad1.left_stick_y, gamepad1.left_stick_x, gamepad1.right_stick_x,
        follower.pose().heading());
follower.manual(powers);
follower.update();
```

Imports: `com.pedropathing.drivetrain.DrivePowers`, `com.pedropathing.follower.ManualDrive`. Give drivers a button that turns field-centric off.

## 8. Draw paths in the Visualizer

Use the web **Visualizer** at <https://pedropathing.com> to draw lines and curves, see the effect of heading interpolation, and copy the pose numbers into code. Double-check the field side (red/blue) and the start pose before every match.

## 9. Debugging checklist

- Robot does not move: is `follower.update()` called every loop? Was `setPose()` called?
- Robot drives the wrong way: motor directions in `Constants`, then pod directions.
- Position drifts or is wrong: re-run the localizer test (section 4, step 5); check the Pinpoint pod offsets and that the pods touch the floor.
- Paths overshoot or wobble: re-run Foresight tuning with a fully charged battery, on the same kind of floor as competition.
- Nothing builds: check Android Studio version and that Gradle synced.
- Still stuck: the Pedro Pathing Discord (link on <https://pedropathing.com>) and the documentation's Troubleshooting page.

## 10. Links

- Pedro Pathing docs: <https://pedropathing.com/docs/pathing>
- Pedro Pathing Quickstart (official): <https://github.com/Pedro-Pathing/Quickstart>
- Team GitHub: <https://github.com/FullMetalFalcons>
