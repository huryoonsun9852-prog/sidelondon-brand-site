Side London Multipage Site

구조:
- index.html: 메인 스크롤 페이지 하나
- brochure.html: Brochure 카드 클릭 시 이동하는 별도 상세 페이지
- poster.html: Poster Pack 상세 페이지 placeholder
- web.html: Web Header 상세 페이지 placeholder
- assets/: 첨부 이미지

반영:
1. index.html은 하나만 있습니다.
2. 메인 페이지의 Applications 섹션은 첨부 레퍼런스처럼 프로젝트 리스트/카드형 레이아웃입니다.
3. Brochure 카드를 누르면 brochure.html로 이동합니다.
4. 파란색 Download 텍스트는 없습니다.


v9 updates:
- Logo System section replaced according to the uploaded reference layout.
- Construction / Clearspace, Print, and On Screen assets are inserted as image files.
- Applications filters now include All, Editorial, Digital, Photo.
- Applications items use Editorial instead of Print where applicable.
- Back to top arrow changed from → to ↑.
- Added photo.html and photo preview asset for the Photo filter.


v10 updates:
- Color System redesigned with both swatch cards and detailed CMYK/RGB rows.
- Typography redesigned with English/Korean panels and H1/H2/Body scale.
- Applications expanded to: Brochure, Poster, Web, Business Card, Logo Motion, Banner, Card News, Caption, Exhibition Catalog, Exterior Shot of the Gallery, Gallery Interior Photos, Photos.
- Applications filters remain All / Editorial / Digital / Photo.


v11 updates:
- Color System lower RGB/CMYK detail rows removed.
- RGB/CMYK values merged directly into the three color cards.
- Applications list confirmed with 12 categories requested by the user.


v12 updates:
- Removed the grey background box from the Typography H1/H2/Body scale area.
- Kept the English/Korean typography panels unchanged.


v13 updates:
- Replaced all Applications subpages with the new referenced layout.
- Removed the previous large hero-style detail pages.
- Applied a left meta column + right title/tags + stacked grey image slots structure.


v14 updates:
- Applications 하위 페이지들의 전체 배경을 흰색으로 변경.
- 이미지 삽입용 회색 박스는 유지.


v15 updates:
- Applied uploaded applications_images.zip to each Applications detail page.
- Detail pages now render uploaded images/videos where available.
- Empty categories retain two grey image slots for later images.
- Main Applications card previews updated for categories with uploaded image assets.

- Brochure: 5 file(s) applied
- Poster: 2 file(s) applied
- Web: 1 file(s) applied
- Business Card: 2 file(s) applied
- Logo Motion: 1 file(s) applied
- Banner: 2 file(s) applied
- Card News: 15 file(s) applied
- Caption: 0 file(s) applied
- Exhibition Catalog: 0 file(s) applied
- Exterior Shot of the Gallery: 0 file(s) applied
- Gallery Interior Photos: 0 file(s) applied
- Photos: 0 file(s) applied


v16 updates:
- Fixed Applications detail pages to use the second reference layout.
- Re-applied uploaded images/videos using stable relative paths inside assets/applications/.
- Final zip is flattened: index.html is at the ZIP root for easier GitHub Pages upload.
- Empty categories keep grey image slots until more files are uploaded.

- Brochure: 5 file(s) applied
- Poster: 2 file(s) applied
- Web: 1 file(s) applied
- Business Card: 2 file(s) applied
- Logo Motion: 1 file(s) applied
- Banner: 2 file(s) applied
- Card News: 15 file(s) applied
- Caption: 0 file(s) applied
- Exhibition Catalog: 0 file(s) applied
- Exterior Shot of the Gallery: 0 file(s) applied
- Gallery Interior Photos: 0 file(s) applied
- Photos: 0 file(s) applied


v17 updates:
- Applications cards are now structured as application-item card components.
- Each card uses a consistent thumbnail / media frame.
- All thumbnails share the same 16:9 frame on desktop and 4:3 on mobile.
- Images/videos use object-fit: contain and remain centered, so original ratios do not change the card size.
- Card title remains top-left and year/category tags remain top-right.
- Vertical spacing between cards is normalized.


v18 updates:
- Brochure and Banner application thumbnails now use object-fit: cover.
- Other application thumbnails continue using object-fit: contain.
- The shared application-item card frame size remains unchanged.


v19 updates:
- All Applications thumbnails now use object-fit: cover.
- Every thumbnail frame is filled with no empty space.
- Shared card frame sizes remain unchanged.


v20 updates:
- Added newly uploaded Exhibition Catalog and Caption images.
- Updated exhibition-catalog.html and caption.html with real media blocks.
- Updated Applications index thumbnails for Exhibition Catalog and Caption.
- Exhibition Catalog: 7 added
- Caption: 3 added
