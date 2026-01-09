# ITPstore

This overview introduces a multi-part project focused on building a store application using MVC architecture, polymorphism, inheritance, and maps, culminating in a customer cart system and a main store menu that extends earlier assignments and prepares you for Test 3.
package controller;

import controller.setup.StoreFactory;
import model.products.*;
import model.people.*;
import view.*;

import java.util.*;
/*
import model.people.Customer;
import model.products.Item;
import model.products.Product;
import model.products.Rentable;
import model.products.StreamableProduct;
import view.BFF;
import view.UI;
import view.UIPopUp;

 */

import java.io.*;
import java.util.*;
import java.util.Map.Entry;

public class ITPStore {

    private Map<ProductType, List<Product>> inventoryMap;
    private Map<String, Customer> customerMap;
    private Customer currentCustomer;
    private Customer guestAccount;
    private UI helper;
    private Map<Integer, Map<Product, Integer>> fulfilledOrders; // orderNumber, customer cart

    private static int ORDER_COUNTER = 100;
    private static final double TAX_PERCENT = .0925;
    private static final double SHIPPING_COST = 4.99;


    public ITPStore() {
        inventoryMap = StoreFactory.setUpStoreProductMap(); //TODO: (as class) or read in from file
        helper = new BFF(); // could switch to UIPopUp as needed
        guestAccount = new Customer("Guest Account", "tempAccount@fake.com");
        currentCustomer = guestAccount;
        customerMap = new HashMap<>(); // TODO:(as class)read in from file
        fulfilledOrders = new HashMap<>(); //TODO: (as class)read in from file
    }

    public void run() {
        helper.print("Welcome to the ITP Store.");
        boolean doneShopping = false;
        while(!doneShopping) {
            StoreMenu menuItem = getMenuItem();
            switch(menuItem) {
                case LOGIN_CREATE: login(); break;
                case LOG_OUT: logout(); break;
                case SHOP_BY_CATEGORY: shopByCategory(); break;
                case VIEW_CART: viewShoppingCart();break;
                case VIEW_RENTALS: this.showRentals(); break;
                case CHECKOUT: checkout(); break;
                case SHOW_STORE_STATS: showStoreStats(); break;
                case QUIT:  doneShopping = true; break;
            } //end switch
            if(helper instanceof BFF && !doneShopping){// put in pause before menu displays again.
                helper.input("Hit enter to continue.");
            }
        }// done Shopping loop
        saveSystemState();
        helper.print("Goodbye. ITP Store shutting down for the day.");
    }

    private StoreMenu getMenuItem() {
        if(helper instanceof  BFF) {
            helper.print("* " + currentCustomer.getName() + " is logged in *");
            String menu = StoreMenu.getMenuOptions();
            int input = helper.inputInt(menu, 0, StoreMenu.getNumOptions() - 1);
            return StoreMenu.getOption(input);
        }
        else {
            Object choice = ((UIPopUp) helper).selectFromArray(StoreMenu.values());
            return (StoreMenu) choice;
        }
    }
    private void shopByCategory() {
        ProductType type = selectCategory();
        buyProductFromList(inventoryMap.get(type), type);
    }
    private ProductType selectCategory() {
        ProductType type =ProductType.UNKNOWN;
        if(helper instanceof BFF) {
            helper.print(ProductType.makeProductTypeMenu());
            int categoryOption = helper.inputInt("Category #", 1, ProductType.values().length - 1);
            type = (ProductType.values()[categoryOption]);
        }
        else{
            Object choice = ((UIPopUp)helper).selectFromArray(ProductType.values());
            type = (ProductType) choice;
        }
        return type;
    }
    private List<Product> getListOfAllProducts(){
        Collection<List<Product>> c = inventoryMap.values();
        List<Product> masterList = new ArrayList<>();
        for(List<Product> list : c) {
            masterList.addAll(list);
        }
        return masterList;
    }
    public void showStoreStats() {
        helper.print("Fulfilled " + fulfilledOrders.size() + " orders so far:");
        for(Integer key: fulfilledOrders.keySet()) {
            Map<Product, Integer> cart = fulfilledOrders.get(key);
            helper.print("\tOrder: " + key + " with " + cart.size() + " distinct products");
            for(Entry<Product, Integer> pairing : cart.entrySet()) {
                helper.print("\t\t" + pairing.getValue() + " of " + pairing.getKey());
            }
        }
    }

    private void saveSystemState() {
        //TODO: (as class) finish this so that we save to a file
        helper.print("Fulfilled " + fulfilledOrders.size() + " orders today:");
        for(Integer key: fulfilledOrders.keySet()) {
            Map<Product, Integer> cart = fulfilledOrders.get(key);
            helper.print("\tOrder: " + key + " with " + cart.size() + " distinct products");
        }
        helper.print("Saving all state not currently implemented. In the future, write to csv files to reflect what was purchased in store.");

        helper.print("SAVING CUSTOMERS....");
        writeCustomerMapToFile();
    }

    private void writeCustomerMapToFile() {
        try(FileOutputStream fos = new FileOutputStream("customerDB.ser")){
            ObjectOutputStream oos = new ObjectOutputStream(fos);
            oos.writeObject(this.customerMap);
            oos.close();
        } catch (FileNotFoundException e) {
            System.err.println("File Not found while saving customer map, data not saved" + e);
        } catch (IOException e) {
            System.err.println("IOException while saving customer map.");
            e.printStackTrace();
        }
    }
    private boolean readCustomerMapFromFile(){
        boolean success = false;
        try(FileInputStream fis = new FileInputStream("customerDB.ser")){
            ObjectInputStream oos = new ObjectInputStream(fis);
            Object o = oos.readObject();
            if(o instanceof Map) {
                this.customerMap = (Map<String, Customer>) o;
                success = true;
            }
            oos.close();
        } catch (FileNotFoundException e) {
            System.err.println("Note: File Not found while trying to read customer map, no data available.");
        } catch (IOException e) {
            System.err.println("Note: IOException while trying to read customer map.");
        } catch (ClassNotFoundException e) {
            success = false;
        }
        return success;
    }


    /**
     * Given a LIST of products, let's the user select one by number to purchase
     * @param products
     */
    private void buyProductFromList(List<Product> products, ProductType type) {
        Collections.sort(products);
        if(products.isEmpty()) {
            helper.print("No items currently available for purchase");
        }
        else {// if there are products to buy, let the customer shop
            do {
                String options = "Select product to buy:\n";
                //Get a nicely formatted list of products by number.
                for (int i = 0; i < products.size(); i++) {
                    Product p = products.get(i);
                    String item = String.format("%d: $%.2f : %s (%s) %.2f* rating\n", i, p.getPrice(), p.getName(), p.getClass().getSimpleName(), p.getRating());
                    options += item;
                }
                int itemNum = helper.inputInt(options + "\nChoose item # (or -1 to not purchase) >>> ", 0, products.size() - 1, -1);
                if (itemNum != -1) {
                    Product p = products.get(itemNum);
                    buyProduct(p);
                }
            } while (helper.inputYesNo("Would you like to purchase something else from this list of " + type + " products?(y/n)"));
        }
    }


    /**
     * Adds the item to the customer's cart.
     * @param p
     */

    private void buyProduct(Product p) {
        boolean verify = helper.inputYesNo("You have selected: " + p + "\nType \"y\" to add this to cart, \"n\" if you don't wish to purchase: ");
        if(verify) {
            if (p instanceof Item) {
                Item i = (Item) p;
                if (i.getQuantity() > 0) {
                    currentCustomer.addProductToCart(i, getQuantityDesired(i));
                    helper.print("Added " + p.getName() + " to cart.");
                } else {
                    helper.print("sorry item is sold out");
                }
            } else if (p instanceof StreamableProduct) {
                currentCustomer.addProductToCart(p);
                helper.print("Added " + p.getName() + " to cart.");
            }
        }
    }


    private int getQuantityDesired(Item item) {
        int qty = item.getQuantity();
        int numProducts = helper.inputInt("How many " + item.getName() + " would you like?", 1, item.getQuantity());
        return numProducts;
    }


    private void login() {
        String email =  helper.input("Please enter your email:");
        if(customerMap.containsKey(email)) {
            signin(email);
        }
        else{
            boolean create = helper.inputYesNo("No account associated with email. Would you like to createAccount y/n");
            if(create){ createAccount(email);}
            else{helper.print("choose login again if you want to try with a different email");}
        }
    }

    private void createAccount(String email) {
        //only gets called when there is no account associated with that email
        String name = helper.inputWord("Please enter the name to associate with account");
        Map<Product, Integer> cart = guestAccount.getCart();
        Customer c = new Customer(name, email);
        if(!cart.isEmpty()){ // guestAccount has items in it.
            int numProducts = cart.size();
            boolean copyCart = helper.inputYesNo("Would you like to copy over the current guest shopping cart with "
                    + numProducts + " items?");
            if (copyCart) {
                Map<Product, Integer> cartCopy = new HashMap<>(cart);
                c = new Customer(name, email, cartCopy);
            }
        }
        currentCustomer = c;
        customerMap.put(email, c);
    }
    private void signin(String email) {
        currentCustomer = customerMap.get(email);
        //TODO: (future version) different kinds of customers, passwords, etc
        helper.print("Welcome back " + currentCustomer.getName());
        checkItemsInCart();
    }
    /**
     *
     */
    private void checkItemsInCart() {
        //if a customer logged in after shopping as guest, their cart might not be accurate
        Map<Product,Integer> guestCartCopy = new HashMap<>(guestAccount.getCart());

        if(!guestCartCopy.isEmpty() && !currentCustomer.getCart().isEmpty()) {
            helper.print("The guest account cart contains " + guestCartCopy.toString());
            helper.print("Your cart contains: " + currentCustomer.cartToString());
            mergeCarts(guestCartCopy, currentCustomer.getCart());

        }
    }
    private void mergeCarts(Map<Product, Integer> guestCartCopy, Map<Product, Integer> cart) {
        helper.print("TODO:  ask to combine or pick cart contents to keep and update items");
        System.err.println("Not yet implemented. Will be a v2 feature.");
        //TODO (as class) version 2
    }

    private void logout() {
        Customer temp = currentCustomer;
        currentCustomer = guestAccount;
        currentCustomer.emptyCart(); //just in case,
        helper.print("Logged " + temp.getName() + " out of ITP store");
    }

    private void showRentals() {
        List<Product> tempList = getListOfAllProducts();
        List<Rentable> rentList = new ArrayList<>();
        for(Product p: tempList) {
            if(p instanceof Rentable) {
                double price = ((Rentable) p).getRentalPrice();
                helper.print("(Rent from : $" + String.format("%.2f", price) + ") - " + p.getName());
            }
        }
    }
    private void viewShoppingCart() {
        helper.print(currentCustomer.cartToString());
    }

    private void checkout() {
        if (currentCustomer == guestAccount) {
            helper.print("You are shopping as a guest. \nPlease login or create an account to place order");
            login();
        }
        else {
            //TODO - from test 3.
            Map<Product, Integer> cart = currentCustomer.getCart();
            int num = 1;
            int desired = cart.size();
            for (Product p : cart.keySet()) {
                double price = p.getPrice();
                // how many are in the cart
                num += price;
                System.out.println(p.getName() + num + price);
            }
            System.out.println("Total is: " + num);
        }


            fulfilledOrders.put(ORDER_COUNTER, new HashMap<>(shoppingCart)); // keep copy for records
            currentCustomer.emptyCart();
            ORDER_COUNTER++;
        }
    }
    public static void main(String[] args) {
        ITPStore store = new ITPStore();
        store.run();
    }

}
