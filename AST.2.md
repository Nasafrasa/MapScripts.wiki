# Functions
Here you will find a list of functions I commonly use in my map scripts.

## ReMapper 3.1.2

### softRemove
```ts
function softRemove(lookup: rm.LOOKUP, id: Array<string>){
    id.forEach((env) =>{
        const sR = new rm.Environment(env, lookup);
        sR.position = [-69420,-69420,-69420];
        sR.push();
    })
};
```

### hardRemove
```ts
function hardRemove(lookup: rm.LOOKUP, id: Array<string>){
    id.forEach((env) =>{
        const hR = new rm.Environment(env, lookup);
        hR.active = false;
        hR.push();
    })
};
```

### animateTrack
```ts
function animateTrack(time: number, duration: number, track: rm.TrackValue, anim: (x: rm.AnimationInternals.AbstractAnimation) => void) {
    const event = new rm.CustomEvent(time).animateTrack(track, duration);
    anim(event.animate);
    event.push(false);
};
```

## ReMapper 4.0.0