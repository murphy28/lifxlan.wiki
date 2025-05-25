You can control your LIFX devices using the `lifxlan` client in two primary ways:

1. **By Device Object** – directly call methods on each device after loading them
2. **By Label** – control devices using their label (case-insensitive and whitespace-trimmed)

---

## Update Colors by Device Object

After loading devices from JSON, you can loop through the devices and set colors individually.

```go
package main

import (
	"fmt"
	"os"
	"time"

	"github.com/lucasb-eyer/go-colorful"
	"github.com/murphy28/lifxlan"
)

func main() {
	lifx, err := lifxlan.NewClient()
	if err != nil {
		fmt.Println("Error creating LIFX client:", err)
		return
	}
	defer lifx.Close()

	content, err := os.ReadFile("devices.json")
	if err != nil {
		fmt.Println("Error reading devices.json:", err)
		return
	}

	err = lifx.LoadDevices(string(content))
	if err != nil {
		fmt.Println("Error loading devices:", err)
		return
	}

	// Create colors
	red := lifxlan.NewColorFromRGB(255, 0, 0)
	green := lifxlan.NewColorFromHSV(120, 100, 100)
	blue, _ := lifxlan.NewColorFromHex("#0000FF")
	purple := lifxlan.ColorfulToLifxColor(colorful.Color{R: 0.313725, G: 0.478431, B: 0.721569})

	// Set colors based on index
	for i, device := range lifx.GetDevices() {
		switch i {
		case 0:
			device.SetColor(red, 1*time.Second)
		case 1:
			device.SetColor(green, 1*time.Second)
		case 2:
			device.SetColor(blue, 1*time.Second)
		case 3:
			device.SetColor(purple, 1*time.Second)
		}
	}
}
````

---

## Update Colors by Device Label

You can also control lights using their labels. Labels are case-insensitive and trimmed of spaces automatically.

```go
package main

import (
	"fmt"
	"os"
	"time"

	"github.com/lucasb-eyer/go-colorful"
	"github.com/murphy28/lifxlan"
)

func main() {
	lifx, err := lifxlan.NewClient()
	if err != nil {
		fmt.Println("Error creating LIFX client:", err)
		return
	}
	defer lifx.Close()

	content, err := os.ReadFile("devices.json")
	if err != nil {
		fmt.Println("Error reading devices.json:", err)
		return
	}

	err = lifx.LoadDevices(string(content))
	if err != nil {
		fmt.Println("Error loading devices:", err)
		return
	}

	// Create colors
	red := lifxlan.NewColorFromRGB(255, 0, 0)
	green := lifxlan.NewColorFromHSV(120, 100, 100)
	blue, _ := lifxlan.NewColorFromHex("#0000FF")
	purple := lifxlan.ColorfulToLifxColor(colorful.Color{R: 0.313725, G: 0.478431, B: 0.721569})

	// Set color by label
	lifx.SetColor("Living Room", red, 1*time.Second)
	lifx.SetColor("Bedroom", green, 1*time.Second)
	lifx.SetColor("Desk Lamp", blue, 1*time.Second)
	lifx.SetColor("Corner Light", purple, 1*time.Second)
}
```

---

## Power On/Off Devices

You can turn devices on or off either via their object or by label:

```go
// Using device object
device.TurnOn()
device.TurnOff()

// Using device label
lifx.TurnOn("Living Room")
lifx.TurnOff("Desk Lamp")
```

---

## Rename Device Labels

You can also change the label (name) of a device:

```go
// Using device object
device.SetLabel("New Label")

// Using label reference
lifx.SetLabel("Old Label", "New Label")
```

---

All client methods that take a label (e.g., `SetColor`, `TurnOn`, `SetLabel`) are **case-insensitive** and **automatically trim whitespace** from both ends.