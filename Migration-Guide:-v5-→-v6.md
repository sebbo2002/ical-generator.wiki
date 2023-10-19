In version 6 some breaking changes were made to make `ical-generator` even better. For more details on why these changes were made, check out these tickets:

* https://github.com/sebbo2002/ical-generator/issues/344
* https://github.com/sebbo2002/ical-generator/issues/467
* https://github.com/sebbo2002/ical-generator/issues/478
* https://github.com/sebbo2002/ical-generator/issues/511
* https://github.com/sebbo2002/ical-generator/issues/517
* https://github.com/sebbo2002/ical-generator/issues/519

<br />
<br />

###  `Calendar.save()` / `saveSync()` was removed

#### Before
```ts
// with Promises
await cal.save(path);

// with Callback
cal.save(path, err => {});

// Sync
cal.saveSync(path);
```

#### After
```ts
// with Promises
import { writeFile } from 'node:fs/promises';
await writeFile(path, cal.toString());

// with Callback
import { writeFile } from 'node:fs';
writeFile(path, cal.toString(), err => {});

// Sync
import { writeFileSync } from 'node:fs';
writeFileSync(path, cal.toString());
```

### `serve()` was removed

#### Before
```ts
cal.serve(res);
```

#### After
```ts
res.writeHead(200, {
    'Content-Type': 'text/calendar; charset=utf-8',
    'Content-Disposition': 'attachment; filename="calendar.ics"'
});

res.end(this.toString());
```

### `toBlob()` was removed

#### Before
```ts
const blob = cal.toBlob();
```

#### After
```ts
const blob = new Blob([cal.toString()], {type: 'text/calendar'});
```

### `toURL()` was removed

#### Before
```ts
const url = cal.toURL();
```

#### After
```ts
const url = URL.createObjectURL(
    new Blob([cal.toString()], {type: 'text/calendar'})
);
```

### `Alarm.interval()` got removed, use `Alarm.repeat()` instead

#### Before
```ts
const alarm = event.createAlarm({
    repeat: 4,
    interval: 2
});
```

#### After
```ts
const alarm = event.createAlarm({
    repeat: {
        times: 4,
        interval: 2
    }
});
```

### `Alarm.repeat()` now gives/takes an object instead of a number

#### Before
```ts
const alarm = event.createAlarm({
    repeat: 4,
    interval: 2
});
```

#### After
```ts
const alarm = event.createAlarm({
    repeat: {
        times: 4,
        interval: 2
    }
});
```

### `Attendee.email` can’t be `null | undefined`

#### Before
```ts
const attendee = event.createAttendee(); // ← Attendee.email would be undefined
attendee.email('mail@example.com');
```

#### After
```ts
const attendee = event.createAttendee({ email: 'mail@example.com' });
```

### `Category.name` can’t be `null | undefined`

#### Before
```ts
const category = event.createCategory(); // ← Category.name would be undefined
category.name('APPOINTMENT');
```

#### After
```ts
const category = event.createCategory({ name: 'APPOINTMENT' });
```
