## Flex Layout Box Model & Terminology
![](http://www.w3.org/TR/css3-flexbox/images/flex-direction-terms.svg)

## Flex Container

![](http://cdn.css-tricks.com/wp-content/uploads/2014/05/flex-container.svg)

### The contents of a flex container:
 - can be laid out in any flow direction (leftwards, rightwards, downwards, or even upwards!)
 - can have their display order reversed or rearranged at the style layer (i.e., visual order can be independent of source and speech order)
 - can be laid out linearly along a single (main) axis or wrapped into multiple lines along a secondary (cross) axis
 - can “flex” their sizes to respond to the available space
 - can be aligned with respect to their container or each other
 - can be dynamically collapsed or uncollapsed along the main axis while preserving the container’s cross size

### Flex Containers: the flex and inline-flex display values
 - all of the column-* properties in the Multicol module have no effect on a flex container.
 - float and clear have no effect on a flex item, and do not take it out-of-flow. However, the float property can still affect box generation by influencing the display property’s computed value.
 - flex container’s margins do not collapse with the margins of its contents.
 - vertical-align has no effect on a flex item.
 - the ::first-line and ::first-letter pseudo-elements do not apply to flex containers.

## Flex Items

![](http://cdn.css-tricks.com/wp-content/uploads/2014/05/flex-items.svg)

### Absolutely-Positioned Flex Children
Absolutely positioned children of a flex container are positioned so that their static position is determined in reference to the main start content-box corner of their flex container

### Flex Item Margins and Paddings
 - The margins of adjacent flex items do not collapse.
 - Auto margins absorb extra space in the corresponding dimension and can be used for alignment and to push adjacent flex items apart

### Collapsed Items
 - visibility: collapse  让item收起

## Flex Properties

 - flex-flow

 - flex-direction

![](http://cdn.css-tricks.com/wp-content/uploads/2014/05/flex-direction1.svg)

 - flex-wrap

![](http://cdn.css-tricks.com/wp-content/uploads/2014/05/flex-wrap.svg)

 - justify-content

![](http://www.w3.org/TR/css3-flexbox/images/flex-pack.svg)

 - align-items

![](http://www.w3.org/TR/css3-flexbox/images/flex-align.svg)

 - align-content

![](http://www.w3.org/TR/css3-flexbox/images/align-content-example.svg)

 - order   reordering

![](http://cdn.css-tricks.com/wp-content/uploads/2014/05/order.svg)

### Flex Lines
 - single-line flex container
 - multi-line flex container

### flex

	PROPERTY       		    INITIAL			OMIT

	flex grow factor		0				1

	flex shrink factor		1				1

	flex basis				auto 			auto


 - flex basis: 0%       VS.    flex basis: auto

![](http://www.w3.org/TR/css3-flexbox/images/rel-vs-abs-flex.svg)


	ABBR.   				VALUE

	flex: none   			0 0 auto

	flex: intial   			0 1 auto

	flex: 0 auto   			0 1 auto

	flex: auto 				1 1 auto

	flex: 正数			  正数 1 0%


### Reference

 - http://www.w3.org/TR/css3-flexbox/  

 - https://developer.mozilla.org/zh-CN/docs/CSS/Tutorials/Using_CSS_flexible_boxes
 - http://css-tricks.com/snippets/css/a-guide-to-flexbox/


 - [http://www.lovejs.me/2014/09/07/flex-study/ ](http://junyuecao.github.io/2014/09/07/flex-study/ ) @junyuecao
 - https://docs.google.com/presentation/d/1MnRSsgTYfW5VpKABP3BqUl12GrDrmVIncLLmiwQUoNA/edit?usp=sharing

 - http://xben185.github.io/html5/flex/index.html @xben185