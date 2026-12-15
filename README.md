const LIMIT=16;
let unlocked=false;
function pool(){const f=full();return unlocked?f:f.slice().sort((x,y)=>x.r-y.r).slice(0,LIMIT)}