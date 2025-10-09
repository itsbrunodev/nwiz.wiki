This guide explains how to use nwiz to create, configure, and export network topologies.

## The Main Interface

The nwiz interface is divided into three main sections:

- **Devices:** A list of all devices in your current network. From here, you can view, configure, or remove each device.
- **Network Visualization:** A visual representation of your network's connections. This helps you understand the topology at a glance.
- **Commands:** A real-time display of the generated Cisco IOS commands for each configured network device.

## Building a Network

Follow these steps to build your topology.

### 1. Adding Devices

1. Click the **Add Device** button.
2. Select a device type (e.g., Router, Switch, PC).
3. Select a specific model from the sub-menu (e.g., 2911, 2960).

The new device will appear in the "Devices" list.

### 2. Connecting Devices

Connections are managed from within a device's interface settings.

1. Click **View** on any device to open its configuration modal.
2. Go to the **Interfaces** tab.
3. Select a physical interface from the list on the left (e.g., `GigabitEthernet0/1`).
4. Use the **Connection** dropdown menu to select the target device and the specific interface to connect to.
5. To remove a connection, click the red **Disconnect** button next to the dropdown.

## Configuring Devices

Each device has a configuration modal with several tabs.

### Routers

- **General:** Set the `Hostname` and a display `Name` for the device.
- **Interfaces:**
  - Toggle the **Port Status** on or off (`no shutdown` or `shutdown`).
  - Assign an **IP Address** and **Subnet Mask**. You can use CIDR notation in the IP field and press `Enter` to auto-fill the mask.
  - Add and configure **Subinterfaces** for "Router on a Stick" setups.
- **Static Routes:**
  - Manually add static routes by providing the destination network, subnet mask, and forwarding information.
  - Click **Calculate Missing Routes** to automatically generate all necessary static routes for connectivity between routers.
- **Passwords:** Manage local users, enable secret, and set passwords for console, VTY, and auxiliary lines.
- **SSH:** Configure SSH settings, including domain name, RSA key modulus, and timeouts.

### Switches

- **General:** Set the `Hostname`, display `Name`, and an `ip default-gateway` for management.
- **Interfaces:**
  - Set the interface **Mode** to `Access` or `Trunk`.
  - For `Access` mode, specify the **Access VLAN**.
  - For `Trunk` mode, specify the **Native VLAN**.
  - Click **Calculate Switchports** to automatically configure all switch ports based on their connections to other devices.
- **Passwords & SSH:** These tabs are identical to the router configuration.

### End Devices (PC, Server, Laptop)

- **General:** Set the display `Name`.
- **Interfaces:**
  - Assign an **IP Address**, **Subnet Mask**, and **Default Gateway**.
  - Manage the device's single network connection.

You are right. The real-time validation is a key feature that should be highlighted in the guide.

I have updated the wiki page to include a new section called "Real-time Issue Detection." This section explains how nwiz automatically finds and displays configuration problems, helping you build a valid and functional network.

Here is the updated section for the wiki.

## Real-time Issue Detection

As you build and configure your network, nwiz runs a real-time validation engine in the background. If any configuration problems are found, an **Issues** panel will appear at the top of the main page.

This panel helps you quickly identify and fix common network errors.

- **Errors (Red):** These are critical issues that will likely prevent your network from functioning correctly, such as duplicate IP addresses.
- **Warnings (Yellow):** These are potential problems or non-standard configurations, like an interface that has an IP address assigned but is currently disabled (`shutdown`).

This immediate feedback loop allows you to correct mistakes before you export the commands or deploy the configuration.

## Saving and Sharing

You can save your work and share it with others.

- **Saving and Loading:**
  1. Click the **Settings** (gear) icon to give your network a name and description.
  2. Click the **Saved** button in the top navigation to view all your saved networks.
  3. From this view, you can **Load** a saved network or **Remove** it.
- **Exporting:**
  - Click **Export** to open the Export Network modal.
  - Copy the generated **Code** to share your network with another nwiz user.
  - Use **Copy URL** to create a shareable link that will automatically load your network.
- **Importing:**
  - Click **Import** to open the Import Network modal.
  - Paste a shared **Code** to load a network.
  - Paste a **Packet Tracer response** from the Packet Tracer Scripting Engine to import an existing topology.
