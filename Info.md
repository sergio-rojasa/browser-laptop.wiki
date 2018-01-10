Input
Search Term - Search term for the search engine.
Search Engine URL - Menu URL link.
Search Engine Favicon - Menu Label.
Output:
A menu component


A Submenu

with the generic components that accept a 

1.Search Engine Favicon

2.Search-Engine URL

Output:

A component that searches for a search term.

js/data/searchProviders.js

app/extensions/brave/locales/en-us/menu.properties

openSearch=Search for "{{selectedVariable}}" is used on a right click context menu for searching a selected term.

js/contextMenus.js

is a component to display a menu item

const searchSelectionMenuItem = (location) => {

  var searchText = textUtils.ellipse(location)

  return {

    label: locale.translation('openSearch').replace(/{{\s*selectedVariable\s*}}/, searchText),

    click: (item) => {

      if (location) {

        let activeFrame = windowStore.getState().get('activeFrameKey')

        let frame = windowStore.getFrame(activeFrame)

        let searchUrl = appStoreRenderer.state.getIn(['searchDetail', 'searchURL']).replace('{searchTerms}',
 encodeURIComponent(location))

        appActions.createTabRequested({

          url: searchUrl,

          isPrivate: frame.get('isPrivate'),

          partitionNumber: frame.get('partitionNumber'),

          windowId: frame.get('windowId')

        })

      }

    }

  }

}
