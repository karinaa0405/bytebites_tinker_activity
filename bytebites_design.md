## UML Class Diagram (Mermaid)

```mermaid
classDiagram
	class Customer {
		+customer_id: int <<PK>>
		+name: str
		+purchase_history: List~Transaction~
		+add_transaction(transaction: Transaction) void
		+get_purchase_history() List~Transaction~
		+is_verified_user() bool
	}

	class Item {
		+item_id: int <<PK>>
		+name: str
		+price: float
		+category: str
		+popularity_rating: float
	}

	class Menu {
		+items: List~Item~
		+add_item(item: Item) void
		+get_all_items() List~Item~
		+filter_by_category(category: str) List~Item~
	}

	class Transaction {
		+transaction_id: int <<PK>>
		+customer_id: int <<FK>>
		+selected_items: List~Item~
		+add_item(item: Item) void
		+compute_total_cost() float
	}

	Customer "1" o-- "0..*" Transaction : purchase_history
	Menu "1" o-- "0..*" Item : contains
	Transaction "1" *-- "1..*" Item : selected_items
	Customer "1" --> "1" Menu : browses
```

### Modeling Assumptions
- A customer's purchase history stores `Transaction` objects.
- A transaction contains one or more selected items.
- Customer-to-menu browsing is modeled as an association.