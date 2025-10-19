import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.io.*;
import java.util.Calendar;
import java.util.HashMap;

public class StudentRegistration extends JFrame {
    private JTextField firstNameField, lastNameField, emailField, confirmEmailField;
    private JPasswordField passwordField, confirmPasswordField;
    private JComboBox<Integer> yearCombo, dayCombo;
    private JComboBox<String> monthCombo;
    private ButtonGroup genderGroup, departmentGroup;
    private JRadioButton maleRadio, femaleRadio;
    private JRadioButton civilRadio, csfRadio, electricalRadio, ecRadio, mechanicalRadio;
    private JTextArea outputArea;
    private HashMap<String, Integer> studentCounters = new HashMap<>();    
    public StudentRegistration() {
        setTitle("Student Registration Form");
        setSize(700, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        createForm();
        loadCounters();
    }
    private void createForm() {
        JPanel mainPanel = new JPanel(new BorderLayout(10, 10));
        mainPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));   
        JPanel formPanel = new JPanel(new GridLayout(0, 2, 5, 5));
        formPanel.setBorder(BorderFactory.createTitledBorder("Registration Form"));
        formPanel.add(new JLabel("First Name:"));
        firstNameField = new JTextField();
        formPanel.add(firstNameField);
        formPanel.add(new JLabel("Last Name:"));
        lastNameField = new JTextField();
        formPanel.add(lastNameField);
        formPanel.add(new JLabel("Email:"));
        emailField = new JTextField();
        formPanel.add(emailField);
        formPanel.add(new JLabel("Confirm Email:"));
        confirmEmailField = new JTextField();
        formPanel.add(confirmEmailField);
        formPanel.add(new JLabel("Password:"));
        passwordField = new JPasswordField();
        formPanel.add(passwordField);
        formPanel.add(new JLabel("Confirm Password:"));
        confirmPasswordField = new JPasswordField();
        formPanel.add(confirmPasswordField);
        formPanel.add(new JLabel("Date of Birth:"));
        JPanel dobPanel = new JPanel(new FlowLayout(FlowLayout.LEFT));
        yearCombo = new JComboBox<>();
        monthCombo = new JComboBox<>();
        dayCombo = new JComboBox<>();
        setupDateComboBoxes();
        dobPanel.add(yearCombo);
        dobPanel.add(monthCombo);
        dobPanel.add(dayCombo);
        formPanel.add(dobPanel);
        formPanel.add(new JLabel("Gender:"));
        JPanel genderPanel = new JPanel(new FlowLayout(FlowLayout.LEFT));
        genderGroup = new ButtonGroup();
        maleRadio = new JRadioButton("Male");
        femaleRadio = new JRadioButton("Female");
        genderGroup.add(maleRadio);
        genderGroup.add(femaleRadio);
        genderPanel.add(maleRadio);
        genderPanel.add(femaleRadio);
        formPanel.add(genderPanel);
        formPanel.add(new JLabel("Department:"));
        JPanel departmentPanel = new JPanel(new GridLayout(3, 2, 5, 5));
        departmentGroup = new ButtonGroup();
        civilRadio = new JRadioButton("Civil");
        csfRadio = new JRadioButton("CSF");
        electricalRadio = new JRadioButton("Electrical");
        ecRadio = new JRadioButton("E&C");
        mechanicalRadio = new JRadioButton("Mechanical");
        departmentGroup.add(civilRadio);
        departmentGroup.add(csfRadio);
        departmentGroup.add(electricalRadio);
        departmentGroup.add(ecRadio);
        departmentGroup.add(mechanicalRadio);
        departmentPanel.add(civilRadio);
        departmentPanel.add(csfRadio);
        departmentPanel.add(electricalRadio);
        departmentPanel.add(ecRadio);
        departmentPanel.add(mechanicalRadio);
        formPanel.add(departmentPanel);
        formPanel.add(new JLabel());
        JPanel buttonPanel = new JPanel(new FlowLayout());
        JButton submitButton = new JButton("Submit");
        JButton cancelButton = new JButton("Cancel");
        submitButton.addActionListener(new SubmitListener());
        cancelButton.addActionListener(e -> clearForm());
        buttonPanel.add(submitButton);
        buttonPanel.add(cancelButton);
        formPanel.add(buttonPanel);
        JPanel outputPanel = new JPanel(new BorderLayout());
        outputPanel.setBorder(BorderFactory.createTitledBorder("Your Data is Below:"));
        outputPanel.setPreferredSize(new Dimension(300, 120)); 
        outputArea = new JTextArea(6, 25); 
        outputArea.setEditable(false);
        outputArea.setFont(new Font("Arial", Font.PLAIN, 11));
        outputPanel.add(new JScrollPane(outputArea), BorderLayout.CENTER);
        mainPanel.add(formPanel, BorderLayout.CENTER);
        mainPanel.add(outputPanel, BorderLayout.SOUTH);
        add(mainPanel);
    }
    private void setupDateComboBoxes() {
        int currentYear = Calendar.getInstance().get(Calendar.YEAR);
        for (int year = currentYear; year >= 1965; year--) {
            yearCombo.addItem(year);
        }
        
        String[] months = {"", "January", "February", "March", "April", "May", "June", 
                          "July", "August", "September", "October", "November", "December"};
        for (String month : months) {
            monthCombo.addItem(month);
        }   
        yearCombo.addActionListener(e -> updateDays());
        monthCombo.addActionListener(e -> updateDays());
    }
    private void updateDays() {
        dayCombo.removeAllItems();   
        Integer year = (Integer) yearCombo.getSelectedItem();
        String month = (String) monthCombo.getSelectedItem();
        if (year == null || month == null || month.isEmpty()) return;
        int monthIndex = getMonthIndex(month);
        int daysInMonth = getDaysInMonth(monthIndex, year);
        for (int day = 1; day <= daysInMonth; day++) {
            dayCombo.addItem(day);
        }
    }
    private int getMonthIndex(String month) {
        String[] months = {"January", "February", "March", "April", "May", "June", 
                          "July", "August", "September", "October", "November", "December"};
        for (int i = 0; i < months.length; i++) {
            if (months[i].equals(month)) return i + 1;
        }
        return 1;
    }
    private int getDaysInMonth(int month, int year) {
        if (month == 2) {
            return (year % 4 == 0 && (year % 100 != 0 || year % 400 == 0)) ? 29 : 28;
        } else if (month == 4 || month == 6 || month == 9 || month == 11) {
            return 30;
        } else {
            return 31;
        }
    }
    private void clearForm() {
        firstNameField.setText("");
        lastNameField.setText("");
        emailField.setText("");
        confirmEmailField.setText("");
        passwordField.setText("");
        confirmPasswordField.setText("");
        genderGroup.clearSelection();
        departmentGroup.clearSelection();
        yearCombo.setSelectedIndex(0);
        monthCombo.setSelectedIndex(0);
        dayCombo.removeAllItems();
        outputArea.setText("");
    }
    private class SubmitListener implements ActionListener {
        public void actionPerformed(ActionEvent e) {
            if (validateForm()) {
                saveStudent();
            }
        }
    }
    private boolean validateForm() {
        if (firstNameField.getText().trim().isEmpty() || 
            lastNameField.getText().trim().isEmpty() ||
            emailField.getText().trim().isEmpty() ||
            confirmEmailField.getText().trim().isEmpty() ||
            passwordField.getPassword().length == 0 ||
            confirmPasswordField.getPassword().length == 0 ||
            yearCombo.getSelectedItem() == null ||
            monthCombo.getSelectedItem() == null ||
            monthCombo.getSelectedIndex() == 0 ||
            dayCombo.getSelectedItem() == null ||
            !genderGroup.getSelection().isSelected() ||
            !isDepartmentSelected()) {       
            JOptionPane.showMessageDialog(this, "Please fill all fields!", "Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        if (!emailField.getText().equals(confirmEmailField.getText())) {
            JOptionPane.showMessageDialog(this, "Emails do not match!", "Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        String password = new String(passwordField.getPassword());
        if (password.length() < 8 || password.length() > 20) {
            JOptionPane.showMessageDialog(this, "Password must be 8-20 characters!", "Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        if (!password.matches(".*[a-zA-Z].*") || !password.matches(".*\\d.*")) {
            JOptionPane.showMessageDialog(this, "Password must contain at least one letter and one digit!", "Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        if (!password.equals(new String(confirmPasswordField.getPassword()))) {
            JOptionPane.showMessageDialog(this, "Passwords do not match!", "Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        int year = (Integer) yearCombo.getSelectedItem();
        int currentYear = Calendar.getInstance().get(Calendar.YEAR);
        int age = currentYear - year;
        if (age < 16 || age > 60) {
            JOptionPane.showMessageDialog(this, "Age must be between 16 and 60 years!", "Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        return true;
    }
    private boolean isDepartmentSelected() {
        return civilRadio.isSelected() || csfRadio.isSelected() || electricalRadio.isSelected() ||
               ecRadio.isSelected() || mechanicalRadio.isSelected();
    }
    private String getSelectedDepartment() {
        if (civilRadio.isSelected()) return "Civil";
        if (csfRadio.isSelected()) return "CSF";
        if (electricalRadio.isSelected()) return "Electrical";
        if (ecRadio.isSelected()) return "E&C";
        if (mechanicalRadio.isSelected()) return "Mechanical";
        return "";
    }
    private void saveStudent() {
        try {
            String studentId = generateStudentId();       
            String firstName = firstNameField.getText().trim();
            String lastName = lastNameField.getText().trim();
            String email = emailField.getText().trim();
            String gender = maleRadio.isSelected() ? "M" : "F";
            String department = getSelectedDepartment();
            int year = (Integer) yearCombo.getSelectedItem();
            String month = (String) monthCombo.getSelectedItem();
            int day = (Integer) dayCombo.getSelectedItem();
            String dob = year + "-" + String.format("%02d", getMonthIndex(month)) + "-" + String.format("%02d", day);
            String output = String.format("ID: %s\nName: %s %s\nGender: %s\nDept: %s\nDOB: %s\nEmail: %s", 
                studentId, firstName, lastName, gender, department, dob, email);
            outputArea.setText(output);
            saveToFile(studentId, firstName, lastName, gender, department, dob, email);
            JOptionPane.showMessageDialog(this, "Student registered successfully!", "Success", JOptionPane.INFORMATION_MESSAGE);
        } catch (Exception ex) {
            JOptionPane.showMessageDialog(this, "Error saving student: " + ex.getMessage(), "Error", JOptionPane.ERROR_MESSAGE);
        }
    }
    private String generateStudentId() {
        int currentYear = Calendar.getInstance().get(Calendar.YEAR);
        String yearKey = String.valueOf(currentYear);   
        int counter = studentCounters.getOrDefault(yearKey, 1);
        String studentId = String.format("%s-%05d", currentYear, counter);
        studentCounters.put(yearKey, counter + 1);
        saveCounters();
        return studentId;
    }
    private void saveToFile(String id, String firstName, String lastName, String gender, 
                           String department, String dob, String email) {
        try (FileWriter writer = new FileWriter("students.csv", true)) {
            String line = String.format("%s,%s,%s,%s,%s,%s,%s%n", 
                id, firstName, lastName, gender, department, dob, email);
            writer.write(line);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    private void loadCounters() {
        int currentYear = Calendar.getInstance().get(Calendar.YEAR);
        studentCounters.put(String.valueOf(currentYear), 1);
    }
    private void saveCounters() {
    }
    public static void main(String[] args) {
        SwingUtilities.invokeLater(new Runnable() {
            public void run() {
                new StudentRegistration().setVisible(true);
            }
        });
    }
}

