class PricingService:
    def __init__(self, tax_rate):
        self.tax_rate = tax_rate

    def calculate_total(self, items, inventory_service, discount_strategy):
        total = 0
        for item_id, qty in items.items():
            total += inventory_service.get_price(item_id) * qty

        total = discount_strategy.apply(total)
        total = total * (1 + self.tax_rate)
        return total