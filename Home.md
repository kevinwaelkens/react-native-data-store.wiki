# React Native Data Store Module Documentation

## Introduction

The `react-native-data-store` module provides a convenient way to manage a data store in your React Native applications. It allows you to read, write, clear values, and even clear the entire data store.

## Installation

Make sure to install the `react-native-data-store` package in your React Native project.

# If not installed, install the package
```sh
yarn add react-native-data-store
```

```sh
npm install react-native-data-store
```

# Methods

Method | Description | Parameters | Returns
-- | -- | -- | --
[readDataStoreValue](#reading-data-from-the-data-store) | Reads a value from the data store for a given key. | key: string | Promise<string>
[writeDataStoreValue](#writing-data-to-the-data-store) | Writes a value to the data store for a given key. | key: string, value: string | Promise<string>
[clearDataStoreValue](#clearing-a-specific-value-from-the-data-store) | Clears a specific value from the data store for a key. | key: string | Promise<string>
[clearDataStore](#clearing-the-entire-data-store) | Clears the entire data store, removing all values. | | Promise<string>

# Usage

### Reading Data from the Data Store
```tsx
const myValue = await readDataStoreValue('myKey');
console.log('Value from the data store:', myValue);
```

### Writing Data to the Data Store
```tsx
await writeDataStoreValue('myKey', 'Hello, Data Store!');
console.log('Value written to the data store successfully.');
```

### Clearing a Specific Value from the Data Store
```tsx
await clearDataStoreValue('myKey');
console.log('Value for "myKey" cleared from the data store.');
```

### Clearing the Entire Data Store
```tsx
await clearDataStore();
console.log('Data store cleared. All values removed.');
`