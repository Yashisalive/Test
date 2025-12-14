// App.js (Main Entry Point)
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import HomeScreen from './screens/HomeScreen';
import PortfolioScreen from './screens/PortfolioScreen';
// Add other screens similarly

const Tab = createBottomTabNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Tab.Navigator>
        <Tab.Screen name="Home" component={HomeScreen} />
        <Tab.Screen name="Portfolio" component={PortfolioScreen} />
        {/* Add more tabs */}
      </Tab.Navigator>
    </NavigationContainer>
  );
}

// screens/HomeScreen.js
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet } from 'react-native';

const HomeScreen = () => {
  const [portfolioValue, setPortfolioValue] = useState(0);

  useEffect(() => {
    // Simulate fetching data from API
    fetchPortfolioData();
  }, []);

  const fetchPortfolioData = async () => {
    // Replace with real API call, e.g., to Alpha Vantage
    const response = await fetch('https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=IBM&apikey=YOUR_API_KEY');
    const data = await response.json();
    setPortfolioValue(parseFloat(data['Global Quote']['05. price']));
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>NJ E-Wealth Clone</Text>
      <Text>Portfolio Value: ${portfolioValue.toFixed(2)}</Text>
      {/* Add charts, buttons, etc. */}
    </View>
  );
};

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  title: { fontSize: 24, fontWeight: 'bold' },
});

export default HomeScreen;
