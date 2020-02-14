# Why

When I started the Shop Component page feature it started out simple and clean. However small feature after small feature was slowly added to this component until finally it reached a point where the component was responsible for fetching a boolean value, `isCollectionLoaded `, from the Store that it did not need but rather its children needed.

# Before 
- [Shop Component](https://github.com/tomzacchia/ecommerce-project/blob/955e2065aa7f3ad7d3bd0b0b3d48ab7dfacc8365/src/pages/shop-page/shop.component.jsx)


# After
- [Shop Component](https://github.com/tomzacchia/ecommerce-project/blob/master/src/pages/shop-page/shop.component.jsx)
- [Collections Overview Container](https://github.com/tomzacchia/ecommerce-project/blob/master/src/components/collections-overview/collections-overview.container.jsx)
- [Spinner HOC](https://github.com/tomzacchia/ecommerce-project/blob/master/src/hoc/spinner.component.jsx)