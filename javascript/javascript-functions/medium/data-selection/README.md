# Data Selection

A data set of gym sessions looks like this:

```ts
[
  { user: 8, duration: 50, equipment: ['bench'] },
  { user: 7, duration: 150, equipment: ['dumbbell', 'kettlebell'] },
  { user: 1, duration: 10, equipment: ['barbell'] },
  { user: 7, duration: 100, equipment: ['bike', 'kettlebell'] },
  { user: 7, duration: 200, equipment: ['bike'] },
  { user: 2, duration: 200, equipment: ['treadmill'] },
  { user: 2, duration: 200, equipment: ['bike'] },
];
```

Each session has the following fields:

- `user`: User ID of the session's user.
- `duration`: Duration of the session, in minutes.
- `equipment`: Array of equipment used during the session, in alphabetical order. There are only five different types of equipment.

Implement `selectData`, a function that returns sessions from the data. It has the interface `selectData(sessions [, options])`. Available options include:

- `user`: Select only sessions with this `id`. If not specified, include all users (subject to other filters).
- `minDuration`: Select only sessions with `duration` equal to or greater than this value. If not specified, include all sessions regardless of duration (subject to other filters).
- `equipment`: Select only sessions where at least one of the specified types of equipment was used. If not specified, include all sessions regardless of equipment used (subject to other filters).
- `merge`: If set to `true`
  - Sessions from the same user should be merged into one object. When merging:
    - Sum up the `duration` fields.
    - Combine all the `equipment` used, de-duplicating the values and sorting alphabetically.
  - Order merged rows by each user's last position in the input array. For example, the user sequence `8, 7, 1, 7, 7, 2, 2` becomes `8, 1, 7, 2`: user `7`'s last session appears after user 1's session.
  - The other filter options should be applied to the merged data.

## Examples

```ts
selectData(sessions);
// [
//   { user: 8, duration: 50, equipment: ['bench'] },
//   { user: 7, duration: 150, equipment: ['dumbbell', 'kettlebell'] },
//   { user: 1, duration: 10, equipment: ['barbell'] },
//   { user: 7, duration: 100, equipment: ['bike', 'kettlebell'] },
//   { user: 7, duration: 200, equipment: ['bike'] },
//   { user: 2, duration: 200, equipment: ['treadmill'] },
//   { user: 2, duration: 200, equipment: ['bike'] },
// ];

selectData(sessions, { user: 2 });
// [
//   { user: 2, duration: 200, equipment: ['treadmill'] },
//   { user: 2, duration: 200, equipment: ['bike'] },
// ];

selectData(sessions, { minDuration: 200 });
// [
//   { user: 7, duration: 200, equipment: ['bike'] },
//   { user: 2, duration: 200, equipment: ['treadmill'] },
//   { user: 2, duration: 200, equipment: ['bike'] },
// ];

selectData(sessions, { minDuration: 400 });
// [];

selectData(sessions, { equipment: ['bike', 'dumbbell'] });
// [
//   { user: 7, duration: 150, equipment: ['dumbbell', 'kettlebell'] },
//   { user: 7, duration: 100, equipment: ['bike', 'kettlebell'] },
//   { user: 7, duration: 200, equipment: ['bike'] },
//   { user: 2, duration: 200, equipment: ['bike'] },
// ];

selectData(sessions, { merge: true });
// [
//   { user: 8, duration: 50, equipment: ['bench'] },
//   { user: 1, duration: 10, equipment: ['barbell'] },
//   { user: 7, duration: 450, equipment: ['bike', 'dumbbell', 'kettlebell'] },
//   { user: 2, duration: 400, equipment: ['bike', 'treadmill'] },
// ];

selectData(sessions, { merge: true, minDuration: 400 });
// [
//   { user: 7, duration: 450, equipment: ['bike', 'dumbbell', 'kettlebell'] },
//   { user: 2, duration: 400, equipment: ['bike', 'treadmill'] },
// ];
```

## Notes

- When `merge` is not true, the returned sessions should remain in their original input order.
- The input objects should not be modified.

## Solutions

```ts
function setHasOverlap<T>(setA: Set<T>, setB: Set<T>) {
  // Bundler doesn't transpile properly when doing for-of for sets.
  for (const val of Array.from(setA)) {
    if (setB.has(val)) {
      return true;
    }
  }

  return false;
}

type Session = { user: number; duration: number; equipment: Array<string> };
type Options = {
  user?: number;
  minDuration?: number;
  equipment?: Array<string>;
  merge?: boolean;
};

export default function selectData(
  sessions: Array<Session>,
  options?: Options,
): Array<Session> {
  // Merge from the end so reversing again restores the original user order.
  const reversedSessions = sessions.slice().reverse();
  const sessionsForUser = new Map();
  const sessionsProcessed: Array<{
    user: number;
    duration: number;
    equipment: Set<string>;
  }> = [];

  reversedSessions.forEach((session) => {
    if (options?.merge && sessionsForUser.has(session.user)) {
      // Update the cloned session already tracked for this user.
      const userSession = sessionsForUser.get(session.user);
      userSession.duration += session.duration;
      session.equipment.forEach((equipment) => {
        userSession.equipment.add(equipment);
      });
    } else {
      const clonedSession = {
        ...session,
        equipment: new Set(session.equipment),
      };

      if (options?.merge) {
        sessionsForUser.set(session.user, clonedSession);
      }

      sessionsProcessed.push(clonedSession);
    }
  });

  sessionsProcessed.reverse();

  const results: Array<Session> = [];
  // Membership checks become O(1) regardless of how many equipment filters were passed in.
  const optionEquipments = new Set(options?.equipment);
  sessionsProcessed.forEach((session) => {
    // Skip the session as soon as it fails any requested filter.
    if (
      (options?.user != null && options?.user !== session.user) ||
      (optionEquipments.size > 0 &&
        !setHasOverlap(optionEquipments, session.equipment)) ||
      (options?.minDuration != null && options?.minDuration > session.duration)
    ) {
      return;
    }

    results.push({
      ...session,
      // Convert the internal Set back to the public array shape.
      equipment: Array.from(session.equipment).sort(),
    });
  });

  return results;
}
```
