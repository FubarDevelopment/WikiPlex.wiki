# Images
_Images allow you to link to images hosted elsewhere and linked from the wiki._

## Optional Parameters
_The following parameters should be added at the end of the image url._

| Name   | Description | Range | Default |
|--------|-------------|-------|---------|
| height | The height of the image | px/pt/pc/in/mm/cm/%/em/ex | None |
| width | The width of the image | px/pt/pc/in/mm/cm/%/em/ex | None |

## Source Markup
```wiki
![](Images_http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321)
![WikiPlex Logo](Images_http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321)
![WikiPlex Logo](Images_http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321,height=50,width=150)
```

## Rendered Markup
![](http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321)<br />
![WikiPlex Logo](http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321)<br />
![WikiPlex Logo](http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321,height=50,width=150)<br />

# Hyperlinking Images
_Images can be hyperlinked using the format below._

## Source Markup
```wiki
![<Friendly Name>](Images_<image name or link to the image>|<URL pointed to by image>)
```

For example:

```wiki
![My Image](Images_http://www.domain.com/myimage.jpg|http://www.domain.com)
```

## Rendered Markup
[![WikiPlex](http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321)](http://wikiplex.codeplex.com/)

# Wrapped Content
_Images also allow you to wrap content around the left or right side of it._

## Source Markup
```wiki
<![](Images_http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321) This content will flow around the image on the right hand side.
>![](Images_http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321) This content will flow around the image on the left hand side.
```

<!--
##### Rendered Markup
<![](http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321) This content will flow around the image on the right hand side.
>![](http://download.codeplex.com/download?ProjectName=WikiPlex&DownloadId=74720&Build=15321) This content will flow around the image on the left hand side.
-->
