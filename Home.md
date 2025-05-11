
import javax.swing.*;
import java.awt.*;

public class TestBorderLayout {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(TestBorderLayout::run);
    }
    private static void run() {
        JFrame frame = new JFrame("BorderLayout demo");
        frame.setDefaultCloseOperation(WindowConstants.DISPOSE_ON_CLOSE);
        Container cp = frame.getContentPane();
        cp.setLayout(new BorderLayout());
        cp.add(new JButton("North"), BorderLayout.NORTH);
        cp.add(new JButton("South"), BorderLayout.SOUTH);
        cp.add(new JButton("East"), BorderLayout.EAST);
        cp.add(new JButton("West"), BorderLayout.WEST);
        cp.add(new JTextField("Center 1"), BorderLayout.CENTER);
        frame.setSize(500, 400);
        frame.setVisible(true);
    }
}


import javax.swing.*;
import java.awt.*;

import static java.awt.GridBagConstraints.*;

public class GridBagLayoutDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(GridBagLayoutDemo::run);
    }

    private static void run() {
        JFrame frame = new JFrame("GridBagLayout demo");
        frame.setDefaultCloseOperation(WindowConstants.DISPOSE_ON_CLOSE);
        Container cp = frame.getContentPane();
        cp.setLayout(new GridBagLayout());
        cp.add(new JButton("1"), new GridBagConstraints(0, 0, 1, 1, 1.0, 0.0, CENTER, NONE, new Insets(0, 0, 0, 0), 0, 0));
        cp.add(new JButton("2"), new GridBagConstraints(1, 0, 1, 1, 1.0, 0.0, CENTER, NONE, new Insets(0, 0, 0, 0), 0, 0));
        cp.add(new JButton("3"), new GridBagConstraints(2, 0, 1, 1, 1.0, 0.0, CENTER, NONE, new Insets(0, 0, 0, 0), 0, 0));
        cp.add(new JButton("4"), new GridBagConstraints(3, 0, 1, 1, 1.0, 0.0, CENTER, NONE, new Insets(0, 0, 0, 0), 0, 0));
        cp.add(new JButton("Center"), new GridBagConstraints(0, 1, 4, 1, 1, 1, CENTER, BOTH, new Insets(10, 10, 10, 10), 0, 0));
        cp.add(new JButton("A"), new GridBagConstraints(0, 2, 2, 1, 1.0, 0.0, CENTER, HORIZONTAL, new Insets(0, 0, 0, 0), 0, 0));
        cp.add(new JButton("B"), new GridBagConstraints(2, 2, 2, 1, 1.0, 0.0, CENTER, HORIZONTAL, new Insets(0, 0, 0, 0), 0, 0));
        frame.setSize(500, 300);
        frame.setVisible(true);
    }
}


import javax.swing.*;

public class JListTest extends JFrame {
    // Create an array of cities.
    String[] cities = { "New York", "Chicago", "Houston",
            "Denver", "Los Angeles", "Seattle",
            "London", "Paris", "New Delhi",
            "Hong Kong", "Tokyo", "Sydney" };
    public JListTest() {
        super("JList demo");
        JScrollPane jScrollPane = new JScrollPane();
        add(jScrollPane);
        JList<String> list = new JList<>(cities);
        list.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        list.setLayoutOrientation(JList.VERTICAL);
        list.addListSelectionListener(e -> {
            if (e.getValueIsAdjusting()) return;
            String selectedCity = list.getSelectedValue();
            System.out.println("Selected city: " + selectedCity);
        });
        jScrollPane.setViewportView(list);
//        add(list);

        setSize(300, 100);
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setVisible(true);
    }
    public static void main(String[] args) {
        new JListTest();
    }
}


import javax.swing.*;
import java.awt.event.ItemEvent;
import java.awt.event.ItemListener;

public class Tabs extends JFrame {
    public Tabs() {
        super("Tabs demo");
        JTabbedPane tabbedPane = new JTabbedPane();
        tabbedPane.addTab("Tab 1", new CitiesPanel());
        tabbedPane.addTab("Tab 2", new ColorsPanel());
        tabbedPane.addTab("Tab 3", new FlavorsPanel());
        add(tabbedPane);
        setSize(300, 200);
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setVisible(true);
    }
    public static void main(String[] args) {
        new Tabs();
    }

    // Make the panels that will be added to the tabbed pane.
    static class CitiesPanel extends JPanel {
        public CitiesPanel() {
            JButton b1 = new JButton("New York"); add(b1);
            JButton b2 = new JButton("London"); add(b2);
            JButton b3 = new JButton("Hong Kong"); add(b3);
            JButton b4 = new JButton("Tokyo"); add(b4);
        }
    }

    static class ColorsPanel extends JPanel {
        public ColorsPanel() {
            JCheckBox cb1 = new JCheckBox("Red");
            add(cb1);
            JCheckBox cb2 = new JCheckBox("Green");
            add(cb2);
            JCheckBox cb3 = new JCheckBox("Blue");
            add(cb3);
        }
    }
    static class FlavorsPanel extends JPanel {
        public FlavorsPanel() {
            JComboBox jcb = new JComboBox();
            jcb.addItem("Vanilla");
            jcb.addItem("Chocolate");
            jcb.addItem("Strawberry");
            add(jcb);

            jcb.addItemListener(new ItemListener() {
                @Override
                public void itemStateChanged(ItemEvent e) {
                    if (e.getStateChange() == ItemEvent.SELECTED){
                        String item = (String) e.getItem();
                        System.out.println("Selected flavor: " + item);
                    }
                }
            });

        }
    }
}


import javax.swing.*;
import java.awt.*;

public class TestBorderLayout {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(TestBorderLayout::run);
    }
    private static void run() {
        JFrame frame = new JFrame("BorderLayout demo");
        frame.setDefaultCloseOperation(WindowConstants.DISPOSE_ON_CLOSE);
        Container cp = frame.getContentPane();
        cp.setLayout(new BorderLayout());
        cp.add(new JButton("North"), BorderLayout.NORTH);
        cp.add(new JButton("South"), BorderLayout.SOUTH);
        cp.add(new JButton("East"), BorderLayout.EAST);
        cp.add(new JButton("West"), BorderLayout.WEST);
        cp.add(new JTextField("Center 1"), BorderLayout.CENTER);
        frame.setSize(500, 400);
        frame.setVisible(true);
    }
}




import javax.swing.*;
import java.awt.*;
import java.awt.event.ItemEvent;
import java.awt.event.ItemListener;

public class TestCheckbox extends JFrame {

    public TestCheckbox() {
        super("TextCheckbox Demo");

        // Use a JPanel with FlowLayout
        JPanel panel = new JPanel();
        panel.setLayout(new FlowLayout());

        JCheckBox checkBox = new JCheckBox("CheckBox");
        checkBox.addItemListener(new ItemListener() {
            @Override
            public void itemStateChanged(ItemEvent e) {
                JCheckBox source = (JCheckBox) e.getItem();
                // Log the state to the console instead of showing a dialog
                System.out.println("Checkbox state: " + source.isSelected());
            }
        });
        panel.add(checkBox);

        // Add panel to frame
        add(panel, BorderLayout.CENTER);

        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setSize(300, 100);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    public static void main(String[] args) {
        // Run on EDT
        SwingUtilities.invokeLater(TestCheckbox::new);
    }
}




import javax.swing.*;

public class TestJTable extends JFrame {
    public TestJTable() {
        super("JTable demo");
        // Initialize column headings.
        String[] colHeads = { "Name", "Extension", "ID#" };
        // Initialize data.
        Object[][] data = {
                { "Gail", "4567", "865" },
                { "Ken", "7566", "555" },
                { "Viviane", "5634", "587" },
                { "Melanie", "7345", "922" },
                { "Anne", "1237", "333" },
                { "John", "5656", "314" },
                { "Matt", "5672", "217" },
                { "Claire", "6741", "444" },
                { "Erwin", "9023", "519" },
                { "Ellen", "1134", "532" },
                { "Jennifer", "5689", "112" },
                { "Ed", "9030", "133" },
                { "Helen", "6751", "145" }
        };
        JTable table = new JTable(data, colHeads);
        add(new JScrollPane(table));
        setSize(300, 100);
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setVisible(true);
    }
    public static void main(String[] args) {
        new TestJTable();
    }
}


import javax.swing.*;

public class TestJTextField extends JFrame {
    public TestJTextField() {
        super("JTextField demo");
        JTextField textField = new JTextField(10);
        textField.addActionListener(e -> {
            String text = textField.getText();
            JOptionPane.showMessageDialog(this, text);
            textField.setText("");
        });
        add(textField);
        setSize(300, 100);
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setVisible(true);
    }
    public static void main(String[] args) {
        new TestJTextField();
    }
}


















