# Vehicle-s-tracking-system
Vehicle Tracking System is a system used to monitor and track vehicles using their location information. It helps users view vehicle details, location, and movement, improving vehicle security, safety, and fleet management.
# Vehicle Tracking System

vehicles = {}

def add_vehicle():
    vehicle_no = input("Enter vehicle number: ")
    driver = input("Enter driver name: ")
    latitude = float(input("Enter latitude: "))
    longitude = float(input("Enter longitude: "))

    vehicles[vehicle_no] = {
        "driver": driver,
        "latitude": latitude,
        "longitude": longitude
    }

    print("Vehicle added successfully!")

def track_vehicle():
    vehicle_no = input("Enter vehicle number to track: ")

    if vehicle_no in vehicles:
        v = vehicles[vehicle_no]
        print("\nVehicle Details")
        print("Vehicle Number:", vehicle_no)
        print("Driver Name:", v["driver"])
        print("Latitude:", v["latitude"])
        print("Longitude:", v["longitude"])
    else:
        print("Vehicle not found!")

def display_vehicles():
    if not vehicles:
        print("No vehicles available.")
        return

    print("\n--- All Vehicles ---")
    for number, v in vehicles.items():
        print("Vehicle:", number)
        print("Driver:", v["driver"])
        print("Location:", v["latitude"], ",", v["longitude"])
        print()

while True:
    print("\n===== VEHICLE TRACKING SYSTEM =====")
    print("1. Add Vehicle")
    print("2. Track Vehicle")
    print("3. Display All Vehicles")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_vehicle()
    elif choice == "2":
        track_vehicle()
    elif choice == "3":
        display_vehicles()
    elif choice == "4":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
