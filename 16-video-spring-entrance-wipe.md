---
name: video-spring-entrance-and-wipe
description: Python promo video: spring pop with overshoot and a left to right title reveal. Use for app intro videos.
---

# video-spring-entrance-and-wipe

## Prompt for the coding agent

For a 1080x1920 promo at 30 fps: the logo pops in while un-rotating, then the script title is revealed left to right, then the tagline rises and fades in.

## Exact values (keep them)

- ease(p) = 1 - e^(-7p) * cos(9p)
- Logo: 0.9 s, starts rotated 35 degrees
- Wipe: starts 0.45 s, lasts 0.8 s
- Tagline: starts 1.1 s, rises 120 px

## Build steps

1. Render each frame with Pillow.
2. Pipe raw RGB frames into ffmpeg (libx264, yuv420p).

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```python
def ease(p):  # spring with overshoot
    p=min(max(p,0),1); return 1-np.exp(-7*p)*np.cos(9*p) if p<1 else 1.0
def text(s,f,col):
    l,t,r,b=f.getbbox(s,anchor='ls'); im=Image.new('RGBA',(r-l+60,b-t+60))
    ImageDraw.Draw(im).text((30-l,30-t),s,font=f,fill=col,anchor='ls'); return im
def put(bg,im,cx,cy,sc=1.0,al=1.0,rot=0):
    if al<=0 or sc<=0.02: return
    if sc!=1: im=im.resize((max(1,int(im.width*sc)),max(1,int(im.height*sc))),Image.BILINEAR)
    if rot: im=im.rotate(rot,expand=True,resample=Image.BICUBIC)
    if al<1: im=im.copy(); im.putalpha(im.getchannel('A').point(lambda v:int(v*al)))
    bg.paste(im,(int(cx-im.width/2),int(cy-im.height/2)),im)

# intro scene, inside frame(t); u = seconds since the scene began
put(bg,logo,540+x,650,ease(u/.9),rot=(1-ease(u/1.1))*35)
r=min(max((u-.45)/.8,0),1)
if r>0:
    c=title.crop((0,0,max(1,int(title.width*r)),title.height))
    bg.paste(c,(int(540-title.width/2+x),1060-title.height//2),c)
put(bg,tag,540+x,1300+(1-ease((u-1.1)/.8))*120,al=min(max((u-1.1)*3,0),1))
```

## Pitfalls

- This is a fragment: `bg`, `u`, `x`, `logo`, `title`, `tag` come from your frame function.

## Done when

- [ ] Logo overshoots then settles; title writes itself in
