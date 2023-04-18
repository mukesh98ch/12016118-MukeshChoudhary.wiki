Welcome to the 12016118-MukeshChoudhary wiki!

Frontend Engineer Assignment

Based on the code below answer the following queries:

1. Explain what the simple List component does.
=> SingleListItem Component: This is a functional component that represents a single list item. It takes four props as input - index, isSelected, onClickHandler, and text. It renders an HTML li element with a background color based on the isSelected prop, and displays the text prop as the content of the list item. It also attaches an onClick event handler to the li element that calls the onClickHandler prop with the index as an argument when the list item is clicked.
WrappedListComponent Component: This is another functional component that serves as a wrapper for the list component. It takes an items prop as input, which is an array of items to be rendered in the list. It manages the selectedIndex state using the useState hook, which represents the currently selected index of the list item. It also defines an effect using the useEffect hook that resets the selectedIndex state to null whenever the items prop changes. the List component is a simple reusable list component in React that renders a list of items with a selected item state and an onClick event handler. It can be used in various applications where a list of items needs to be displayed and managed.


2.What problems / warnings are there with code?
=> Incorrect usage of useState in WrappedListComponent: The useState hook is being used incorrectly in the WrappedListComponent. The syntax for useState is const [stateValue, setStateFunction] = useState(initialValue), but in the code, it is written as const [setSelectedIndex, selectedIndex] = useState();, where setSelectedIndex and selectedIndex are used interchangeably, which may cause unexpected behavior. You should update the state declaration to provide an initial value for selectedIndex and use a different name for the state setter function, like this:

const [selectedIndex, setSelectedIndex] = useState(null); // Provide an initial value of null

Incorrect usage of useEffect in WrappedListComponent: The useEffect hook is used to reset the selectedIndex state to null whenever the items prop changes. However, the dependency array [items] is not specified, which may cause the effect to run on every render, leading to unnecessary re-renders. You should update the useEffect declaration to specify [items] as the dependency array, like this:

useEffect(() => {
  setSelectedIndex(null);
}, [items]); // Specify [items] as the dependency array

Incorrect PropTypes validation in WrappedListComponent: The PropTypes validation for the items prop is incorrect. Instead of PropTypes.array(PropTypes.shapeOf({...})), it should be PropTypes.arrayOf(PropTypes.shape({...})). Here's the correct usage:

WrappedListComponent.propTypes = {
  items: PropTypes.arrayOf(PropTypes.shape({
    text: PropTypes.string.isRequired,
  })),
};

Memoization may not be necessary for all components: The SingleListItem and WrappedListComponent components are wrapped with the memo function, which is used for performance optimization by memoizing the components and preventing unnecessary re-renders. However, memoization may not be necessary for all components, especially small and simple components like SingleListItem. Memoization should be used judiciously and only for components that actually benefit from it in terms of performance optimization.

3.Please fix, optimize, and/or modify the component as much as you think is necessary.
=> 
import React, { useState, useEffect, memo } from 'react';
import PropTypes from 'prop-types';

// Single List Item
const SingleListItem = ({ index, isSelected, onClickHandler, text }) => {
  return (
    <li
      style={{ backgroundColor: isSelected ? 'green' : 'red' }}
      onClick={() => onClickHandler(index)} // Fix: onClickHandler should be wrapped in an arrow function
    >
      {text}
    </li>
  );
};

SingleListItem.propTypes = {
  index: PropTypes.number,
  isSelected: PropTypes.bool,
  onClickHandler: PropTypes.func.isRequired,
  text: PropTypes.string.isRequired,
};

// List Component
const List = ({ items }) => {
  const [selectedIndex, setSelectedIndex] = useState(null); // Fix: Update state variable name

  useEffect(() => {
    setSelectedIndex(null);
  }, [items]);

  const handleClick = index => {
    setSelectedIndex(index);
  };

  return (
    <ul style={{ textAlign: 'left' }}>
      {items.map((item, index) => (
        <SingleListItem
          key={index} // Fix: Add a unique key prop for list items
          onClickHandler={() => handleClick(index)}
          text={item.text}
          index={index}
          isSelected={selectedIndex === index} // Fix: Compare with current index
        />
      ))}
    </ul>
  );
};

List.propTypes = {
  items: PropTypes.arrayOf(
    PropTypes.shape({
      text: PropTypes.string.isRequired,
    })
  ),
};

List.defaultProps = {
  items: null,
};

export default memo(List);


