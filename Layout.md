Our guiding principle for layout is that components should not provide surrounding white space. Instead, spacing between elements is owned entirely by layout components. This approach ensures that components are as composable as possible while keeping white space completely predictable.

All of the components referenced below can be infinitely nested within each other to create a wide variety of standard layouts. Getting a firm grasp of these components is an essential part of working effectively with this starter.

We borrow ideas for layout heavily from [Braid Design System](https://seek-oss.github.io/braid-design-system/).

<!--toc-start-->

- [Box](#box)
- [Card](#card)
- [Flex](#flex)
- [Columns](#columns)
- [Stacks](#stacks)
  - [HStack](#hstack)
  - [VStack](#vstack)

<!--toc-end-->

# Stack

The most common white space on screen is between elements stacked vertically. For this use case, we provide a ‘Stack’ component that accepts a ‘space’ prop.

```js
<Stack space={32}>
  <Heading>Heading</Heading>
  <Text>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse
    dignissim dapibus elit, vel egestas felis pharetra non. Cras malesuada,
    massa nec ultricies efficitur, lectus ante consequat magna, a porttitor
    massa ex ut quam.
  </Text>
  <Text>
    Phasellus ipsum tortor, aliquet dapibus fermentum in, mollis vel metus.
    Vestibulum malesuada ante eu velit malesuada, nec ultricies sapien
    finibus. Aenean rutrum in sem a ullamcorper. Integer ut euismod urna.
    Interdum et malesuada fames ac ante ipsum primis in faucibus.
  </Text>
</Stack>
```