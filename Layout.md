Our guiding principle for layout is that components should not provide surrounding white space. Instead, spacing between elements is owned entirely by layout components. This approach ensures that components are as composable as possible while keeping white space completely predictable.

All of the components referenced below can be infinitely nested within each other to create a wide variety of standard layouts. Getting a firm grasp of these components is an essential part of working effectively with this starter.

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