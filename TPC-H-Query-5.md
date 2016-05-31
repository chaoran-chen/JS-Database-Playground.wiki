# TPC-H Query 5

### SQL
``` SQL
select
        n_name,
        sum(l_extendedprice * (1 - l_discount)) as revenue
from
        customer,
        orders,
        lineitem,
        supplier,
        nation,
        region
where
        c_custkey = o_custkey
        and l_orderkey = o_orderkey
        and l_suppkey = s_suppkey
        and c_nationkey = s_nationkey
        and s_nationkey = n_nationkey
        and n_regionkey = r_regionkey
        and r_name = 'ASIA'
        and o_orderdate >= date '1994-01-01'
        and o_orderdate < date '1995-01-01'
group by
        n_name
order by
        revenue desc
```

### Generated Code by [17d31d1](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var ppppl_table, ppppl_i, ppppl_col_s_suppkey, supplier___s_suppkey, ppppl_col_s_nationkey, supplier___s_nationkey, pppprllllp_table, pppprllllp_i, pppprllllp_col_r_name, region___r_name, pppprllllp_col_r_regionkey, region___r_regionkey, pppprlllr_table, pppprlllr_i, pppprlllr_col_n_name, nation___n_name, pppprlllr_col_n_regionkey, nation___n_regionkey, pppprlllr_col_n_nationkey, nation___n_nationkey, pppprlll_map, pppprlll_leftTuple, pppprllr_table, pppprllr_i, pppprllr_col_c_nationkey, customer___c_nationkey, pppprllr_col_c_custkey, customer___c_custkey, pppprll_map, pppprll_leftTuple, pppprlrp_table, pppprlrp_i, pppprlrp_col_o_custkey, orders___o_custkey, pppprlrp_col_o_orderkey, orders___o_orderkey, pppprlrp_col_o_orderdate, orders___o_orderdate, pppprl_map, pppprl_leftTuple, pppprr_table, pppprr_i, pppprr_col_l_orderkey, lineitem___l_orderkey, pppprr_col_l_extendedprice, lineitem___l_extendedprice, pppprr_col_l_discount, lineitem___l_discount, pppprr_col_l_suppkey, lineitem___l_suppkey, ppppr_map, ppppr_leftTuple, pppp_map, pppp_leftTuple, revenue_calc, pp_map, pp_key, pp_group, pp_i, pp_values, pp_iter, pp_tuple, pp_tupleKey, pp_tupleValue, revenue, p_tuples, p_i, value;
p_tuples = [];
pp_map = lf.structs.map.create();
pppp_map = lf.structs.map.create();
ppppl_table = this.store.getTables().get('supplier');
ppppl_col_s_suppkey = ppppl_table.getColumns().get('s_suppkey');
ppppl_col_s_nationkey = ppppl_table.getColumns().get('s_nationkey');
for (ppppl_i = 0; ppppl_i < ppppl_table.size(); ppppl_i++) {
    supplier___s_suppkey = ppppl_col_s_suppkey.get(ppppl_i);
    supplier___s_nationkey = ppppl_col_s_nationkey.get(ppppl_i);
    pppp_map.set('' + supplier___s_suppkey + '+++' + supplier___s_nationkey + '+++' + supplier___s_nationkey, {
        supplier___s_suppkey: supplier___s_suppkey,
        supplier___s_nationkey: supplier___s_nationkey
    });
}
ppppr_map = lf.structs.map.create();
pppprl_map = lf.structs.map.create();
pppprll_map = lf.structs.map.create();
pppprlll_map = lf.structs.map.create();
pppprllllp_table = this.store.getTables().get('region');
pppprllllp_col_r_name = pppprllllp_table.getColumns().get('r_name');
pppprllllp_col_r_regionkey = pppprllllp_table.getColumns().get('r_regionkey');
for (pppprllllp_i = 0; pppprllllp_i < pppprllllp_table.size(); pppprllllp_i++) {
    region___r_name = pppprllllp_col_r_name[pppprllllp_i];
    region___r_regionkey = pppprllllp_col_r_regionkey.get(pppprllllp_i);
    if (region___r_name === 'ASIA') {
        pppprlll_map.set('' + region___r_regionkey, {
            region___r_name: region___r_name,
            region___r_regionkey: region___r_regionkey
        });
    }
}
pppprlllr_table = this.store.getTables().get('nation');
pppprlllr_col_n_name = pppprlllr_table.getColumns().get('n_name');
pppprlllr_col_n_regionkey = pppprlllr_table.getColumns().get('n_regionkey');
pppprlllr_col_n_nationkey = pppprlllr_table.getColumns().get('n_nationkey');
for (pppprlllr_i = 0; pppprlllr_i < pppprlllr_table.size(); pppprlllr_i++) {
    nation___n_name = pppprlllr_col_n_name[pppprlllr_i];
    nation___n_regionkey = pppprlllr_col_n_regionkey.get(pppprlllr_i);
    nation___n_nationkey = pppprlllr_col_n_nationkey.get(pppprlllr_i);
    pppprlll_leftTuple = pppprlll_map.get('' + nation___n_regionkey);
    if (pppprlll_leftTuple !== undefined) {
        region___r_name = pppprlll_leftTuple.region___r_name;
        region___r_regionkey = pppprlll_leftTuple.region___r_regionkey;
        pppprll_map.set('' + nation___n_nationkey, {
            region___r_name: region___r_name,
            region___r_regionkey: region___r_regionkey,
            nation___n_name: nation___n_name,
            nation___n_regionkey: nation___n_regionkey,
            nation___n_nationkey: nation___n_nationkey
        });
    }
}
pppprllr_table = this.store.getTables().get('customer');
pppprllr_col_c_nationkey = pppprllr_table.getColumns().get('c_nationkey');
pppprllr_col_c_custkey = pppprllr_table.getColumns().get('c_custkey');
for (pppprllr_i = 0; pppprllr_i < pppprllr_table.size(); pppprllr_i++) {
    customer___c_nationkey = pppprllr_col_c_nationkey.get(pppprllr_i);
    customer___c_custkey = pppprllr_col_c_custkey.get(pppprllr_i);
    pppprll_leftTuple = pppprll_map.get('' + customer___c_nationkey);
    if (pppprll_leftTuple !== undefined) {
        region___r_name = pppprll_leftTuple.region___r_name;
        region___r_regionkey = pppprll_leftTuple.region___r_regionkey;
        nation___n_name = pppprll_leftTuple.nation___n_name;
        nation___n_regionkey = pppprll_leftTuple.nation___n_regionkey;
        nation___n_nationkey = pppprll_leftTuple.nation___n_nationkey;
        pppprl_map.set('' + customer___c_custkey, {
            region___r_name: region___r_name,
            region___r_regionkey: region___r_regionkey,
            nation___n_name: nation___n_name,
            nation___n_regionkey: nation___n_regionkey,
            nation___n_nationkey: nation___n_nationkey,
            customer___c_nationkey: customer___c_nationkey,
            customer___c_custkey: customer___c_custkey
        });
    }
}
pppprlrp_table = this.store.getTables().get('orders');
pppprlrp_col_o_custkey = pppprlrp_table.getColumns().get('o_custkey');
pppprlrp_col_o_orderkey = pppprlrp_table.getColumns().get('o_orderkey');
pppprlrp_col_o_orderdate = pppprlrp_table.getColumns().get('o_orderdate');
for (pppprlrp_i = 0; pppprlrp_i < pppprlrp_table.size(); pppprlrp_i++) {
    orders___o_custkey = pppprlrp_col_o_custkey.get(pppprlrp_i);
    orders___o_orderkey = pppprlrp_col_o_orderkey.get(pppprlrp_i);
    orders___o_orderdate = pppprlrp_col_o_orderdate.get(pppprlrp_i);
    if (orders___o_orderdate >= 757382400000 && orders___o_orderdate < 788918400000) {
        pppprl_leftTuple = pppprl_map.get('' + orders___o_custkey);
        if (pppprl_leftTuple !== undefined) {
            region___r_name = pppprl_leftTuple.region___r_name;
            region___r_regionkey = pppprl_leftTuple.region___r_regionkey;
            nation___n_name = pppprl_leftTuple.nation___n_name;
            nation___n_regionkey = pppprl_leftTuple.nation___n_regionkey;
            nation___n_nationkey = pppprl_leftTuple.nation___n_nationkey;
            customer___c_nationkey = pppprl_leftTuple.customer___c_nationkey;
            customer___c_custkey = pppprl_leftTuple.customer___c_custkey;
            ppppr_map.set('' + orders___o_orderkey, {
                region___r_name: region___r_name,
                region___r_regionkey: region___r_regionkey,
                nation___n_name: nation___n_name,
                nation___n_regionkey: nation___n_regionkey,
                nation___n_nationkey: nation___n_nationkey,
                customer___c_nationkey: customer___c_nationkey,
                customer___c_custkey: customer___c_custkey,
                orders___o_custkey: orders___o_custkey,
                orders___o_orderkey: orders___o_orderkey,
                orders___o_orderdate: orders___o_orderdate
            });
        }
    }
}
pppprr_table = this.store.getTables().get('lineitem');
pppprr_col_l_orderkey = pppprr_table.getColumns().get('l_orderkey');
pppprr_col_l_extendedprice = pppprr_table.getColumns().get('l_extendedprice');
pppprr_col_l_discount = pppprr_table.getColumns().get('l_discount');
pppprr_col_l_suppkey = pppprr_table.getColumns().get('l_suppkey');
for (pppprr_i = 0; pppprr_i < pppprr_table.size(); pppprr_i++) {
    lineitem___l_orderkey = pppprr_col_l_orderkey.get(pppprr_i);
    lineitem___l_extendedprice = pppprr_col_l_extendedprice.get(pppprr_i);
    lineitem___l_discount = pppprr_col_l_discount.get(pppprr_i);
    lineitem___l_suppkey = pppprr_col_l_suppkey.get(pppprr_i);
    ppppr_leftTuple = ppppr_map.get('' + lineitem___l_orderkey);
    if (ppppr_leftTuple !== undefined) {
        region___r_name = ppppr_leftTuple.region___r_name;
        region___r_regionkey = ppppr_leftTuple.region___r_regionkey;
        nation___n_name = ppppr_leftTuple.nation___n_name;
        nation___n_regionkey = ppppr_leftTuple.nation___n_regionkey;
        nation___n_nationkey = ppppr_leftTuple.nation___n_nationkey;
        customer___c_nationkey = ppppr_leftTuple.customer___c_nationkey;
        customer___c_custkey = ppppr_leftTuple.customer___c_custkey;
        orders___o_custkey = ppppr_leftTuple.orders___o_custkey;
        orders___o_orderkey = ppppr_leftTuple.orders___o_orderkey;
        orders___o_orderdate = ppppr_leftTuple.orders___o_orderdate;
        pppp_leftTuple = pppp_map.get('' + lineitem___l_suppkey + '+++' + customer___c_nationkey + '+++' + nation___n_nationkey);
        if (pppp_leftTuple !== undefined) {
            supplier___s_suppkey = pppp_leftTuple.supplier___s_suppkey;
            supplier___s_nationkey = pppp_leftTuple.supplier___s_nationkey;
            revenue_calc = lineitem___l_extendedprice * (1 - lineitem___l_discount);
            pp_key = '' + nation___n_name;
            if (!pp_map.get(pp_key)) {
                pp_map.set(pp_key, {});
            }
            pp_group = pp_map.get(pp_key);
            if (pp_group.revenue === undefined) {
                pp_group.revenue = revenue_calc;
            } else {
                pp_group.revenue = pp_group.revenue + revenue_calc;
            }
        }
    }
}
pp_iter = pp_map.entries();
while ((pp_tuple = pp_iter.next().value) !== undefined) {
    pp_tupleKey = pp_tuple[0];
    pp_tupleValue = pp_tuple[1];
    pp_values = pp_tupleKey.split('+++');
    nation___n_name = pp_values[0];
    revenue = pp_tupleValue.revenue;
    p_tuples.push({
        nation___n_name: nation___n_name,
        revenue: revenue
    });
}
p_tuples.sort(function (tuple1, tuple2) {
    if (tuple1.revenue < tuple2.revenue) {
        return 1;
    }
    if (tuple1.revenue > tuple2.revenue) {
        return -1;
    }
    return 0;
});
for (p_i = 0; p_i < p_tuples.length; p_i++) {
    nation___n_name = p_tuples[p_i].nation___n_name;
    revenue = p_tuples[p_i].revenue;
    this.results.push({
        nation___n_name: nation___n_name,
        revenue: revenue
    });
}
```