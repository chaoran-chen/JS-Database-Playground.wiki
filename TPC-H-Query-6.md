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

### Generated Code by [f680b4b](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var ppp_table, ppp_i, ppp_col_l_extendedprice, lineitem___l_extendedprice, ppp_col_l_discount, lineitem___l_discount, ppp_col_l_shipdate, lineitem___l_shipdate, ppp_col_l_quantity, lineitem___l_quantity, p_map, p_key, p_group, p_i, p_values, p_iter, p_tuple, p_tupleKey, p_tupleValue, revenue, value;
p_map = lf.structs.map.create();
ppp_table = this.store.getTables().get('lineitem');
ppp_col_l_extendedprice = ppp_table.getColumns().get('l_extendedprice');
ppp_col_l_discount = ppp_table.getColumns().get('l_discount');
ppp_col_l_shipdate = ppp_table.getColumns().get('l_shipdate');
ppp_col_l_quantity = ppp_table.getColumns().get('l_quantity');
for (ppp_i = 0; ppp_i < ppp_table.size(); ppp_i++) {
    lineitem___l_extendedprice = ppp_col_l_extendedprice.get(ppp_i);
    lineitem___l_discount = ppp_col_l_discount.get(ppp_i);
    lineitem___l_shipdate = ppp_col_l_shipdate.get(ppp_i);
    lineitem___l_quantity = ppp_col_l_quantity.get(ppp_i);
    if (lineitem___l_shipdate >= 757382400000 && lineitem___l_shipdate < 788918400000 && lineitem___l_discount >= 0.05 && lineitem___l_discount <= 0.07 && lineitem___l_quantity < 24) {
        p_key = 'ONLY_GROUP';
        if (!p_map.get(p_key)) {
            p_map.set(p_key, {});
        }
        p_group = p_map.get(p_key);
        if (p_group.revenue === undefined) {
            p_group.revenue = lineitem___l_extendedprice * lineitem___l_discount;
        } else {
            p_group.revenue = p_group.revenue + lineitem___l_extendedprice * lineitem___l_discount;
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