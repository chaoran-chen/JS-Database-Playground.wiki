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

### Generated Code by [f680b4b](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var pppl_table, pppl_i, pppl_col_s_suppkey, supplier___s_suppkey, pppl_col_s_nationkey, supplier___s_nationkey, ppprllllp_table, ppprllllp_i, ppprllllp_col_r_name, region___r_name, ppprllllp_col_r_regionkey, region___r_regionkey, ppprlllr_table, ppprlllr_i, ppprlllr_col_n_name, nation___n_name, ppprlllr_col_n_regionkey, nation___n_regionkey, ppprlllr_col_n_nationkey, nation___n_nationkey, ppprlll_map, ppprlll_leftTuple, ppprllr_table, ppprllr_i, ppprllr_col_c_nationkey, customer___c_nationkey, ppprllr_col_c_custkey, customer___c_custkey, ppprll_map, ppprll_leftTuple, ppprlrp_table, ppprlrp_i, ppprlrp_col_o_custkey, orders___o_custkey, ppprlrp_col_o_orderkey, orders___o_orderkey, ppprlrp_col_o_orderdate, orders___o_orderdate, ppprl_map, ppprl_leftTuple, ppprr_table, ppprr_i, ppprr_col_l_orderkey, lineitem___l_orderkey, ppprr_col_l_extendedprice, lineitem___l_extendedprice, ppprr_col_l_discount, lineitem___l_discount, ppprr_col_l_suppkey, lineitem___l_suppkey, pppr_map, pppr_leftTuple, ppp_map, ppp_leftTuple, pp_map, pp_key, pp_group, pp_i, pp_values, pp_iter, pp_tuple, pp_tupleKey, pp_tupleValue, revenue, p_tuples, p_i, value;
p_tuples = [];
pp_map = lf.structs.map.create();
ppp_map = lf.structs.map.create();
pppl_table = this.store.getTables().get('supplier');
pppl_col_s_suppkey = pppl_table.getColumns().get('s_suppkey');
pppl_col_s_nationkey = pppl_table.getColumns().get('s_nationkey');
for (pppl_i = 0; pppl_i < pppl_table.size(); pppl_i++) {
    supplier___s_suppkey = pppl_col_s_suppkey.get(pppl_i);
    supplier___s_nationkey = pppl_col_s_nationkey.get(pppl_i);
    ppp_map.set('' + supplier___s_suppkey + '+++' + supplier___s_nationkey + '+++' + supplier___s_nationkey, {
        supplier___s_suppkey: supplier___s_suppkey,
        supplier___s_nationkey: supplier___s_nationkey
    });
}
pppr_map = lf.structs.map.create();
ppprl_map = lf.structs.map.create();
ppprll_map = lf.structs.map.create();
ppprlll_map = lf.structs.map.create();
ppprllllp_table = this.store.getTables().get('region');
ppprllllp_col_r_name = ppprllllp_table.getColumns().get('r_name');
ppprllllp_col_r_regionkey = ppprllllp_table.getColumns().get('r_regionkey');
for (ppprllllp_i = 0; ppprllllp_i < ppprllllp_table.size(); ppprllllp_i++) {
    region___r_name = ppprllllp_col_r_name[ppprllllp_i];
    region___r_regionkey = ppprllllp_col_r_regionkey.get(ppprllllp_i);
    if (region___r_name === 'ASIA') {
        ppprlll_map.set('' + region___r_regionkey, {
            region___r_name: region___r_name,
            region___r_regionkey: region___r_regionkey
        });
    }
}
ppprlllr_table = this.store.getTables().get('nation');
ppprlllr_col_n_name = ppprlllr_table.getColumns().get('n_name');
ppprlllr_col_n_regionkey = ppprlllr_table.getColumns().get('n_regionkey');
ppprlllr_col_n_nationkey = ppprlllr_table.getColumns().get('n_nationkey');
for (ppprlllr_i = 0; ppprlllr_i < ppprlllr_table.size(); ppprlllr_i++) {
    nation___n_name = ppprlllr_col_n_name[ppprlllr_i];
    nation___n_regionkey = ppprlllr_col_n_regionkey.get(ppprlllr_i);
    nation___n_nationkey = ppprlllr_col_n_nationkey.get(ppprlllr_i);
    ppprlll_leftTuple = ppprlll_map.get('' + nation___n_regionkey);
    if (ppprlll_leftTuple !== undefined) {
        region___r_name = ppprlll_leftTuple.region___r_name;
        region___r_regionkey = ppprlll_leftTuple.region___r_regionkey;
        ppprll_map.set('' + nation___n_nationkey, {
            region___r_name: region___r_name,
            region___r_regionkey: region___r_regionkey,
            nation___n_name: nation___n_name,
            nation___n_regionkey: nation___n_regionkey,
            nation___n_nationkey: nation___n_nationkey
        });
    }
}
ppprllr_table = this.store.getTables().get('customer');
ppprllr_col_c_nationkey = ppprllr_table.getColumns().get('c_nationkey');
ppprllr_col_c_custkey = ppprllr_table.getColumns().get('c_custkey');
for (ppprllr_i = 0; ppprllr_i < ppprllr_table.size(); ppprllr_i++) {
    customer___c_nationkey = ppprllr_col_c_nationkey.get(ppprllr_i);
    customer___c_custkey = ppprllr_col_c_custkey.get(ppprllr_i);
    ppprll_leftTuple = ppprll_map.get('' + customer___c_nationkey);
    if (ppprll_leftTuple !== undefined) {
        region___r_name = ppprll_leftTuple.region___r_name;
        region___r_regionkey = ppprll_leftTuple.region___r_regionkey;
        nation___n_name = ppprll_leftTuple.nation___n_name;
        nation___n_regionkey = ppprll_leftTuple.nation___n_regionkey;
        nation___n_nationkey = ppprll_leftTuple.nation___n_nationkey;
        ppprl_map.set('' + customer___c_custkey, {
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
ppprlrp_table = this.store.getTables().get('orders');
ppprlrp_col_o_custkey = ppprlrp_table.getColumns().get('o_custkey');
ppprlrp_col_o_orderkey = ppprlrp_table.getColumns().get('o_orderkey');
ppprlrp_col_o_orderdate = ppprlrp_table.getColumns().get('o_orderdate');
for (ppprlrp_i = 0; ppprlrp_i < ppprlrp_table.size(); ppprlrp_i++) {
    orders___o_custkey = ppprlrp_col_o_custkey.get(ppprlrp_i);
    orders___o_orderkey = ppprlrp_col_o_orderkey.get(ppprlrp_i);
    orders___o_orderdate = ppprlrp_col_o_orderdate.get(ppprlrp_i);
    if (orders___o_orderdate >= 757382400000 && orders___o_orderdate < 788918400000) {
        ppprl_leftTuple = ppprl_map.get('' + orders___o_custkey);
        if (ppprl_leftTuple !== undefined) {
            region___r_name = ppprl_leftTuple.region___r_name;
            region___r_regionkey = ppprl_leftTuple.region___r_regionkey;
            nation___n_name = ppprl_leftTuple.nation___n_name;
            nation___n_regionkey = ppprl_leftTuple.nation___n_regionkey;
            nation___n_nationkey = ppprl_leftTuple.nation___n_nationkey;
            customer___c_nationkey = ppprl_leftTuple.customer___c_nationkey;
            customer___c_custkey = ppprl_leftTuple.customer___c_custkey;
            pppr_map.set('' + orders___o_orderkey, {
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
ppprr_table = this.store.getTables().get('lineitem');
ppprr_col_l_orderkey = ppprr_table.getColumns().get('l_orderkey');
ppprr_col_l_extendedprice = ppprr_table.getColumns().get('l_extendedprice');
ppprr_col_l_discount = ppprr_table.getColumns().get('l_discount');
ppprr_col_l_suppkey = ppprr_table.getColumns().get('l_suppkey');
for (ppprr_i = 0; ppprr_i < ppprr_table.size(); ppprr_i++) {
    lineitem___l_orderkey = ppprr_col_l_orderkey.get(ppprr_i);
    lineitem___l_extendedprice = ppprr_col_l_extendedprice.get(ppprr_i);
    lineitem___l_discount = ppprr_col_l_discount.get(ppprr_i);
    lineitem___l_suppkey = ppprr_col_l_suppkey.get(ppprr_i);
    pppr_leftTuple = pppr_map.get('' + lineitem___l_orderkey);
    if (pppr_leftTuple !== undefined) {
        region___r_name = pppr_leftTuple.region___r_name;
        region___r_regionkey = pppr_leftTuple.region___r_regionkey;
        nation___n_name = pppr_leftTuple.nation___n_name;
        nation___n_regionkey = pppr_leftTuple.nation___n_regionkey;
        nation___n_nationkey = pppr_leftTuple.nation___n_nationkey;
        customer___c_nationkey = pppr_leftTuple.customer___c_nationkey;
        customer___c_custkey = pppr_leftTuple.customer___c_custkey;
        orders___o_custkey = pppr_leftTuple.orders___o_custkey;
        orders___o_orderkey = pppr_leftTuple.orders___o_orderkey;
        orders___o_orderdate = pppr_leftTuple.orders___o_orderdate;
        ppp_leftTuple = ppp_map.get('' + lineitem___l_suppkey + '+++' + customer___c_nationkey + '+++' + nation___n_nationkey);
        if (ppp_leftTuple !== undefined) {
            supplier___s_suppkey = ppp_leftTuple.supplier___s_suppkey;
            supplier___s_nationkey = ppp_leftTuple.supplier___s_nationkey;
            pp_key = '' + nation___n_name;
            if (!pp_map.get(pp_key)) {
                pp_map.set(pp_key, {});
            }
            pp_group = pp_map.get(pp_key);
            if (pp_group.revenue === undefined) {
                pp_group.revenue = lineitem___l_extendedprice * (1 - lineitem___l_discount);
            } else {
                pp_group.revenue = pp_group.revenue + lineitem___l_extendedprice * (1 - lineitem___l_discount);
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