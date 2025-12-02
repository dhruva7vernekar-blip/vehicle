from vehicle import vehicle_info

def test_vehicle_info():
    expected_output = (
        "Vehicle Number: KA01AB1234\n"
        "Owner Name: dhruv\n"
        "Vehicle Type: Car\n"
        "Year of Manufacture: 2020"
    )

    result = vehicle_info("KA01AB1234", "Samarth", "Car", 2020)
    assert result == expected_output<img width="663" height="302" alt="image" src="https://github.com/user-attachments/assets/713f65d2-6cb2-4823-8e33-8bcbbf6731f2" />
