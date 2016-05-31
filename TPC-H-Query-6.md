# TPC-H Query 6

### SQL
``` SQL
select
        sum(l_extendedprice * l_discount) as revenue
from
        lineitem
where
        l_shipdate >= date '1994-01-01'
        and l_shipdate < date '1995-01-01'
        and l_discount between 0.06 - 0.01 and 0.06 + 0.01
        and l_quantity < 24
```

### Generated Code by [17d31d1](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var pppp_table, pppp_i, pppp_col_l_extendedprice, lineitem___l_extendedprice, pppp_col_l_discount, lineitem___l_discount, pppp_col_l_shipdate, lineitem___l_shipdate, pppp_col_l_quantity, lineitem___l_quantity, revenue_calc, p_map, p_key, p_group, p_i, p_values, p_iter, p_tuple, p_tupleKey, p_tupleValue, revenue, value;
p_map = lf.structs.map.create();
pppp_table = this.store.getTables().get('lineitem');
pppp_col_l_extendedprice = pppp_table.getColumns().get('l_extendedprice');
pppp_col_l_discount = pppp_table.getColumns().get('l_discount');
pppp_col_l_shipdate = pppp_table.getColumns().get('l_shipdate');
pppp_col_l_quantity = pppp_table.getColumns().get('l_quantity');
for (pppp_i = 0; pppp_i < pppp_table.size(); pppp_i++) {
    lineitem___l_extendedprice = pppp_col_l_extendedprice.get(pppp_i);
    lineitem___l_discount = pppp_col_l_discount.get(pppp_i);
    lineitem___l_shipdate = pppp_col_l_shipdate.get(pppp_i);
    lineitem___l_quantity = pppp_col_l_quantity.get(pppp_i);
    if (lineitem___l_shipdate >= 757382400000 && lineitem___l_shipdate < 788918400000 && lineitem___l_discount >= 0.05 && lineitem___l_discount <= 0.07 && lineitem___l_quantity < 24) {
        revenue_calc = lineitem___l_extendedprice * lineitem___l_discount;
        p_key = 'ONLY_GROUP';
        if (!p_map.get(p_key)) {
            p_map.set(p_key, {});
        }
        p_group = p_map.get(p_key);
        if (p_group.revenue === undefined) {
            p_group.revenue = revenue_calc;
        } else {
            p_group.revenue = p_group.revenue + revenue_calc;
        }
    }
}
p_iter = p_map.entries();
while ((p_tuple = p_iter.next().value) !== undefined) {
    p_tupleKey = p_tuple[0];
    p_tupleValue = p_tuple[1];
    revenue = p_tupleValue.revenue;
    this.results.push({ revenue: revenue });
}
```