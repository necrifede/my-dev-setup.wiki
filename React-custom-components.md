Here are my react custom components

## Simple Multi Select

based on [custom dropdown](https://blog.logrocket.com/building-a-custom-dropdown-menu-component-for-react-e94f02ced4a1/)

```javascript
import { useEffect, useState } from 'react';
import { arrayOf, bool, object, string } from 'prop-types';
import { o } from 'ramda';
import { cx, isNilOrEmptyString } from 'ramda-extension';
import { useIntl } from 'react-intl';

import { withFormField, withGeneratedId } from '../../utils';
import m from '../../messages';

import { getSelected, isSelected } from './utils';
import Item from './Item';

export const MultiSelect = ({
	id,
	generatedId,
	label,
	options,
	enableSelectAll = false,
	meta: { active, error, touched } = {},
	input: { onChange, onFocus, onBlur } = {},
	disabled,
}) => {
	const [isOpen, setIsOpen] = useState(false);
	const [items, setItems] = useState(options);
	const intl = useIntl();
	const fieldId = id || generatedId;

	useEffect(() => {
		onChange(items.filter(isSelected).map(({ value }) => value));
	}, [items, onChange]);

	useEffect(() => {
		const closeMultiSelect = () => {
			setIsOpen(false);
			onBlur();
		};

		if (isOpen) {
			onFocus();
			window.addEventListener('click', closeMultiSelect);
		}

		return () => {
			window.removeEventListener('click', closeMultiSelect);
		};
	}, [isOpen, onFocus, onBlur]);

	const toogleList = () => setIsOpen((prevIsOpen) => !prevIsOpen);

	const selectItem = ({ value }) => {
		setItems((previous) =>
			previous.map(({ selected = false, ...item }) =>
				value === item.value ? { ...item, selected: !selected } : { ...item, selected }
			)
		);
	};

	const getSelectedValues = getSelected({
		allSelected: intl.formatMessage(m.multiSelectAll),
		manySelected: intl.formatMessage(m.multiSelectManySelected),
	});

	const setSelectAllItems = (selected) =>
		setItems((items) => items.map((item) => ({ ...item, selected })));

	return (
		<div
			className={cx('form-group--select', {
				'has-error': error && touched,
				'has-value': !isNilOrEmptyString(getSelectedValues(items)),
				'is-focused': active,
				disabled,
			})}
		>
			<label htmlFor={fieldId}>{label}</label>
			<input
				id={fieldId}
				onClick={toogleList}
				className="form-control"
				value={getSelectedValues(items)}
				readOnly
			/>
			{error && touched && <div className="invalid-feedback">{error}</div>}

			{isOpen && (
				<div className="multiselect-list">
					{enableSelectAll && (
						<Item
							key="multiselect-item-all"
							identifier="multiselect-item-all"
							item={{
								value: 'multiselect-item-all',
								label: intl.formatMessage(m.multiSelectAll),
								selected: items.every(({ selected }) => selected),
							}}
							selectItem={() => {
								if (items.every(({ selected }) => selected)) {
									setSelectAllItems(false);
								} else {
									setSelectAllItems(true);
								}
							}}
						/>
					)}
					{items.map((item, index) => (
						<Item key={index} identifier={index} item={item} selectItem={selectItem} />
					))}
				</div>
			)}
		</div>
	);
};

MultiSelect.propTypes = {
	disabled: bool,
	enableSelectAll: bool,
	generatedId: string,
	id: string,
	input: object,
	label: string,
	meta: object,
	name: string.isRequired,
	options: arrayOf(string),
};

export default o(withGeneratedId, withFormField)(MultiSelect);
```