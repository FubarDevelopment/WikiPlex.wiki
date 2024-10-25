# Video Support

_The video macro allows you to insert video media into your wiki page_

## Required Parameters
| Name | Description                 | Range                                         |
|------|-----------------------------|-----------------------------------------------|
| url  | absolute url to video media | n/a                                           |
| type | media type of the video     | flash/quicktime/real/windows/youtube/c9/vimeo |

## Optional Parameters

| Name   | Description             | Range                     | Default |
|--------|-------------------------|---------------------------|---------|
| align  | alignment of the video  | left/center/right         | center  |
| height | height of the video     | px/pt/pc/in/mm/cm/%/em/ex | 285px   |
| width  | width of the video      | px/pt/pc/in/mm/cm/%/em/ex | 320px   |

## Source Markup
```wiki
{video:url=mms://wm.microsoft.com/ms/msnse/0607/28366/CodePlexTeam_Final_MBR.wmv,type=windows}
```

## Rendered Markup
```wiki
{video:url=mms://wm.microsoft.com/ms/msnse/0607/28366/CodePlexTeam_Final_MBR.wmv,type=windows}
```
