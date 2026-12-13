
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Student_management {

    // Structure
    struct Student {
        int stud_id;
        string name;
        string department;
    }

    // Array
    Student[] Students;

    // Add student details
    function add_stud(
        int stud_id,
        string memory name,
        string memory department
    ) public {
        Student memory stud = Student(
            stud_id,
            name,
            department
        );

        Students.push(stud);
    }

    // Get student details
    function getStudent(int stud_id)
        public view
        returns (string memory, string memory)
    {
        for (uint i = 0; i < Students.length; i++) {
            Student memory stud = Students[i];

            if (stud.stud_id == stud_id) {
                return (stud.name, stud.department);
            }
        }

        return ("Not Found", "Not Found");
    }

    // Fallback function
    fallback() external payable {
    }
}
