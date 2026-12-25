---
name: video-scene-transitions
description: Python promo video: scenes slide out left, flash in, phones spring up and float over moving lights. Use between feature slides.
---

# video-scene-transitions

## Prompt for the coding agent

Each feature scene lasts about 2.4 s. The old scene slides left in the last 0.22 s, the new one starts with a brief light flash, the phone springs up from below with a tilt and keeps floating. Background lights drift continuously.

## Exact values (keep them)

- Slide out: 0.22 s, quadratic, 900 px
- Flash: 0.18 s, Cyan, alpha 120 to 0
- Phone: rises 1300 px, float 10 px, sway 1.5 degrees
- End card pills: 0.14 s stagger

## Build steps

1. Keep a list of scene start times.
2. Compute local time `u` and time left for each scene.
3. Render the background small (135x240) and upscale.

## Reference code (copied from Cool Gits)

Shared colors, imports and `LocalMotion` are in `00-shared-setup.md`.

```python
def back(t):  # moving lights, rendered small then scaled
    y,x=np.mgrid[0:240,0:135].astype(np.float32)
    img=np.zeros((240,135,3),np.float32)+N
    for cx,cy,r,col,k in ((67+55*np.sin(t*.9),70+30*np.cos(t*.7),70,S,.85),(67-60*np.cos(t*.6),200+20*np.sin(t),60,C,.6),(110*abs(np.sin(t*.4)),140,35,B,.3)):
        a=(np.exp(-((x-cx)**2+(y-cy)**2)/(r*r*.5))*k)[...,None]; img=img*(1-a)+np.array(col)*a
    return Image.fromarray(img.astype(np.uint8)).resize((W,H),Image.BICUBIC).convert('RGBA')

def frame(t):
    bg=back(t)
    i=max(k for k in range(6) if t>=cuts[k]); u=t-cuts[i]; left=cuts[i+1]-t
    out=1 if i==5 else min(1,left/.22); x=0 if i==5 else -(1-out)**2*900
    if i==0:
        put(bg,logo,540+x,650,ease(u/.9),rot=(1-ease(u/1.1))*35)
        r=min(max((u-.45)/.8,0),1)
        if r>0:
            c=title.crop((0,0,max(1,int(title.width*r)),title.height))
            bg.paste(c,(int(540-title.width/2+x),1060-title.height//2),c)
        put(bg,tag,540+x,1300+(1-ease((u-1.1)/.8))*120,al=min(max((u-1.1)*3,0),1))
    elif i<5:
        a,b,c,p=sc[i-1]
        put(bg,a,540+x,210,ease(u/.6)); put(bg,b,540+x,330,ease((u-.12)/.6))
        put(bg,c,540+x,450,al=min(max((u-.3)*3,0),1))
        side=1 if i%2 else -1
        put(bg,p,540+x*1.4,1200+(1-ease(u/.9))*1300+np.sin(u*2)*10,0.96+u*.025,rot=side*(1-ease(u/1.1))*14+side*np.sin(u*1.7)*1.5)
    else:
        e=ease(u/1.0)
        put(bg,ph['042'],540-270*e,1110,0.62,rot=10*e); put(bg,ph['043'],540+270*e,1110,0.62,rot=-10*e)
        put(bg,ph['041'],540,1080+(1-e)*1200,0.74)
        put(bg,end1,540,190,ease(u/.6)); put(bg,end2,540,310,ease((u-.25)/.6))
        for k,(px,py) in enumerate(((200,470),(540,470),(870,470),(220,1660),(540,1660),(850,1660))):
            put(bg,pills[k],px,py+np.sin(t*3+k)*8,ease((u-.6-k*.14)/.6) if u>.6+k*.14 else 0)
        put(bg,cta,540,1790,(ease((u-1.8)/.8)+.03*np.sin(t*6)) if u>1.8 else 0)
    if i>0 and u<.18: bg.alpha_composite(Image.new('RGBA',(W,H),L+(int(120*(1-u/.18)),)))
    return bg.convert('RGB')
```

## Pitfalls

- This relies on `put`, `ease` and prepared images from your script; `put` is in `16-video-spring-entrance-wipe.md`.
- Flashing effects can bother some viewers; keep it brief and faint.

## Done when

- [ ] Cuts feel quick with no empty frames
